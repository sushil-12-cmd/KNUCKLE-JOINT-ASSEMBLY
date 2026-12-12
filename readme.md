# Knuckle Joint

**Name:** Sushil Shiva R **Reg. No:** 212224250017

## Aim
To model a knuckle joint (eye end, fork end, pin, collar and split pin), assemble it, and prepare its 3D (STL) model and 2D orthographic drawing.

## Software / Tools Used
CAD or scripting software used to create the model (name it, for example SolidWorks, AutoCAD, or Python), a PDF viewer, and GitHub for uploading.

## Theory
A knuckle joint connects two rods whose axes lie in the same plane and that need a small angular movement. It is used in tie rods, valve rod linkages and roof trusses, and it resists tensile loads along the rods.

## Working
1. One rod ends in an **eye**, and the other ends in a **fork** with two plates.
2. The eye fits into the gap between the fork plates.
3. A **pin** passes through the fork holes and the eye hole, joining the two rods.
4. The pin head sits on one side, and a **collar** is fitted on the other.
5. A **split pin** through the end of the pin holds the collar and stops the pin sliding out.
6. When the rods are pulled apart, the load passes from one rod to the eye, then to the pin, then to the fork, then to the other rod. The pin is loaded in double shear.

## Design Data (d = 20 mm)

| Part | Dimension |
|---|---|
| Rod and pin diameter | d = 20 mm |
| Eye thickness | 1.25d = 25 mm |
| Fork plate thickness (each) | 0.75d = 15 mm |
| Outer diameter of eye/fork end | 2d = 40 mm |
| Pin head and collar diameter | 1.5d = 30 mm |
| Pin head and collar thickness | 0.5d = 10 mm |
| Split pin diameter | 5 mm |
| Overall length | 230 mm |

## Parts List

| Sl. | Part | Qty | Material |
|---|---|---|---|
| 1 | Eye end with rod | 1 | Mild steel |
| 2 | Fork end with rod | 1 | Mild steel |
| 3 | Pin | 1 | Mild steel |
| 4 | Collar | 1 | Mild steel |
| 5 | Split pin | 1 | Mild steel |


## Procedure
1. Fix the units as millimetres and take d = 20 mm.
2. Model the eye end: draw the 40 mm boss with a 20 mm hole, extrude 25 mm, and add the 20 mm rod.
3. Model the fork end: make two plates of 15 mm thickness with a 25 mm gap, join them with the bridge block, and add the rod.
4. Model the pin with a 30 mm head, 10 mm thick, on a 20 mm shaft.
5. Model the collar (30 mm outside diameter, 20 mm bore, 10 mm thick) and the split pin (5 mm diameter).
6. Assemble the parts by aligning the pin axis with the eye and fork holes.
7. Export the assembly as an **STL** file.
8. Prepare the drawing sheet with the front view (sectioned), top view and side view.
9. Add dimensions, part numbers, the bill of materials and the title block with name and register number.
10. Save the drawing as a **PDF**.
11. Upload both files to GitHub (see the earlier GitHub steps).

## Result
The knuckle joint was modelled and assembled, and the STL model and PDF drawing were prepared and uploaded to GitHub.
<img width="1672" height="941" alt="image" src="https://github.com/user-attachments/assets/29ec3ef4-0821-4cff-a557-0c1e52069141" />


