## STLover: A Simple and Powerful STL 3D Model Viewer for Haiku

### About

STLover is an intuitive 3D model viewer designed specifically for Haiku, for working with STL (stereolithography) files.  It focuses on ease of use while providing powerful tools for visualization, analysis, and basic editing of 3D models.  The application is suitable for a wide range of users: engineers, designers, 3D printing enthusiasts, and anyone who needs an effective tool for working with STL files.

![mainwindow](https://github.com/user-attachments/assets/8b7d8404-b052-44f5-9971-a3168213c799)

### Features

#### 1. Model Viewing

* **Supported Formats:**
    * STL (ASCII)
    * STL (Binary)

* **Viewing Modes:**
    * **Points:** Displays the model as a set of points.
    * **Wireframe:** Displays the edges of the model.
    * **Solid:**  Renders the model in a solid gray color.

<img src="https://github.com/user-attachments/assets/51d59212-f139-4ec3-877a-6e5f29e79c96" width=256><img src="https://github.com/user-attachments/assets/22b23369-9f01-4e49-bd6b-cc936fe528c1" width=256><img src="https://github.com/user-attachments/assets/f13d82a7-e1df-47b2-b725-ef6e02587e55" width=256>

* **Projections:**
    * **Perspective:** Creates a realistic view with perspective.
    * **Orthographic:** Provides an accurate representation of dimensions without perspective distortion.

* **Navigation:**
    * **Mouse:**
        * **Rotate:** Hold left mouse button and drag.
        * **Pan:** Hold right mouse button and drag.
        * **Zoom:** Rotate the mouse wheel.
    * **Keyboard:**
        * **Rotate:** Arrow keys. Hold Ctrl for 90-degree increments.
        * **Zoom:** "+" and "-" keys.
        * **Reset View:** Spacebar.

* **Visual Aids:**
    * **Bounding Box:** Visualizes the model's dimensions.
    * **OXY Plane:**  Provides an orientation reference.
    * **Coordinate Axes:** Displays X, Y, and Z axes either on the OXY plane or as a compass in the bottom-right corner of the screen.

<img src="https://github.com/user-attachments/assets/283b4406-9d4b-410e-85a8-7fe14daaf79e" width=256><img src="https://github.com/user-attachments/assets/d957a35f-e26e-4815-85b4-501be232c5bf" width=256><img src="https://github.com/user-attachments/assets/c1549084-5e48-4ac5-9408-0d58f4c98f1d" width=256>


#### 2. Model Editing

* **Transformations:**
    * **Translation:** Absolute and relative positioning.
    * **Rotation:** Around X, Y, and Z axes.
    * **Scaling:** Uniform and per-axis scaling.
    * **Mirroring:** Across XY, XZ, and YZ planes.

![screenshot161](https://github.com/user-attachments/assets/ddb262fc-4fe4-4ad1-9c03-f5d4bb56a13b)
![screenshot162](https://github.com/user-attachments/assets/a61f1cbd-ba91-4574-b64c-4a35b9d3f3a5)

![screenshot164](https://github.com/user-attachments/assets/0fd8ca0a-0006-46e7-9e45-ca248d955682)
![screenshot165](https://github.com/user-attachments/assets/5b65d73c-c2ea-43e5-8b3b-636fe0685378)

* **Geometry Fixing:**
    * **Find and connect nearby facets**
    * **Correct bad facets**
    * **Remove facets with no neighbors**
    * **Add facets to fill holes**
    * **Check and fix normals direction**
    * **Check and fix normal values**
    * **Reverse all facets and normals direction**

![screenshot159](https://github.com/user-attachments/assets/0c49748f-0674-4f69-9920-1fbd5fa25034)


#### 3. Additional Features

* **Model Information:** "View" -> "Statistics".
* **Export:** "File" -> "Save As..." (Geomview OFF, Autodesk DXF, Wavefront OBJ, VRML, STL (ASCII), STL (Binary)).


### Installation

Install STLover via HaikuDepot or from the terminal using the command:

```bash
pkgman install stlover
```
