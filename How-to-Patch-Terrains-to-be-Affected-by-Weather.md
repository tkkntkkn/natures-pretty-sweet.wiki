When the weather affects a terrain, the code is really swapping terrain A out for terrain B. The terrain swaps are handled by a mod extension called "TerrainWeatherReactions".

If you want a terrain you have to be affected by rain, snow, etc, add a patch extension. You do not need a patch extension if your terrains are...
* Floors (has `<designationCategory>Floors</designationCategory>` or  ParentName="FloorBase")
* Rough Hewn Stones (generated from stone by the game)

...because my code tries really hard to not mess with these guys.

## Example of the Path Operation:

	<Operation Class="PatchOperationAddModExtension">
		<xpath>*/TerrainDef[defName = "TKKN_SoilWet"]</xpath>
		<value>
			<li Class="TKKN_NPS.TerrainWeatherReactions">
				<alertOnLoad>False</alertOnLoad>
				<tideTerrain />
				<floodTerrain />
				<wetTerrain></wetTerrain>
				<freezeTerrain />
				<freezeAt />
				<baseOverride>Soil</baseOverride>
				<wetAt>0</wetAt>
				<isSalty>False</isSalty>
				<holdFrost>True</holdFrost>
			</li>
		</value>
	</Operation>


## Breakdown of what that all means:

### The ones you should care about:
**floodTerrain**- what the terrain becomes when a body of water near it floods. Because you can't build structures in water, ideally your terrain shouldn't flood if someone can build on it.
Example: 
* River Deposit - `<wetTerrain>WaterShallow</wetTerrain>`

**wetTerrain** - this is what the terrain becomes when it gets wet. Most terrains become the wet versions of themselves (soil goes to wet soil). Mud, however, is set to `<wetTerrain>WaterShallow</wetTerrain>`. Lava is hot and rain cools it to `<wetTerrain>TKKN_LavaRock_RoughHewn</wetTerrain>`.

**wetAt **- this is the threshold for when a terrain is considered "wet" and switches to wetTerrain. Usually, it'll be 0. Some terrains (like lava) have it set higher. A cell's wetness caps at 4, so setting this over 3 will make it so it'll never change.

**freezeTerrain**- what the terrain turns to when it freezes. Only soggy or lava terrains have this. 
Examples: 
* Lava: `<freezeTerrain>TKKN_LavaRock_RoughHewn</freezeTerrain>`
* River Deposit: `<freezeTerrain>TKKN_MuddyIce</freezeTerrain>`
* Water Shallow: `<freezeTerrain>TKKN_Ice</freezeTerrain>`

**Freezeat**: the temperature that this terrain freezes at. Usually 0.
* Hot Springs: `<freezeAt>-2</freezeAt>`
* Lava: `<freezeAt>4</freezeAt>`

**holdFrost**: whether frost should form here. For heat emitting terrains and waters, it should be false. Floors and rough hewn stone are already false.

**temperatureAdjust**: how much hotter pawns should get by standing on this terrain.
* Hot Springs: `<temperatureAdjust>5</temperatureAdjust>`
* Cold Springs: `<temperatureAdjust>-10</temperatureAdjust>`
* Lava doesn't actually use this, it just sets them on fire.

### Other options:
**alertOnLoad**- this is purely for debugging and should be false.

**tideTerrain**- this is what the terrain should go to when the tide is high. Only beach sand works with tides right now, so it looks like... `<tideTerrain>WaterOceanShallow</tideTerrain>`

**isSalty**: almost always false, if true salt weeds will grow here.
