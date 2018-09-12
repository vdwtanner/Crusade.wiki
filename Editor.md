The editor can be accessed either by running CrusadeLevelEditor.exe or selecting "Level Editor" from the title menu.

_Unless otherwise stated, all directories listed are in your Crusade folder._

## Start up
In order to use the editor, you will first need to tell it where a couple of XML files are. _Unfortunately this must be done each time the editor is opened, so don't close it until you are sure you are done editing_.
1. Go to Map > Tiles > "Load Tileset" and in the window that opens browse to the `img` directory, and select `Tiles.xml`. If successful, you should now see a list of tile names in the left side panel.
2. Go to Map > Enemies > "Load Enemy list" and in the window that opens browse to the `img` directory, and select `Enemy.xml`. If successful, you should now see a list of enemy names in the left side panel.

Now that you have the required xml files loaded, you can create a new world file or open an existing one.

## Create a new file
1. Go to File > New
2. Specify the height and width of your world in blocks
3. Specify the number of layers to your world. The worlds in the built in campaign for Crusade use 5 layers (this will be explained in more detail later)
4. Specify the active layer index. This is the layer that the player will be colliding with. The campaign worlds use Layer 2.
5. Click "Create"

### Layers

Each layer contains a grid of blocks, some of which the player can interact with, some of which are just there for aesthetics. Layers are drawn such that the smallest indexed layer is drawn first. Layers are 0 indexed. Layers greater than the active layer are just for visuals, blocks on the active layer will collide with the player, abilities, enemies, etc., and blocks on layers less than the active layer can be destroyed but will not collide with the player, abilities, or enemies.

**Example layer usage** (this is how campaign worlds are set up):

    Layer 4: Background tiles
    Layer 3: Ladder tiles
    Layer 2: Active Layer
    Layer 1: durable foreground objects like walls and tree trunks
    Layer 0: foliage (such as grass and leaves)
This setup gives you a good amount of artistic freedom. Experiment with objects on multiple layers to provide a sense of depth to your levels.

## Open an existing file
To open an existing file, go to File > Open in the toolbar. In the window that opens, browse to `img/Worlds` and select the world file you would like to open.

# Controls
## Movement
- WASD to move the camera
- Q to zoom in
- E to zoom out

## Tile placement
- V pencil tool (will automatically switch to Tile placement)
    - Click to place a tile
- B box tool (will automatically switch to Tile placement)
    - Click once to choose box start, click a second time to select box extent