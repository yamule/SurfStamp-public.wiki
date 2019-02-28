# Examples
Please download "SurfStamp_with_example.zip" from [Release page](https://github.com/yamule/SurfStamp-public/releases)!

& cd to the decompressed ./example directory.

The resulting objects will be saved as debug.obj (& texture & material files) or debug_extrude.stl.

These objects were made by v0.18 (or v0.18 alpha).

## Plain
![plain](https://raw.githubusercontent.com/yamule/SurfStamp-public/master/docs/img/plain.png)

`java -jar ../SurfStamp.jar -pdb 3zsj_prot.pdb -nowater -ligand 3zsj_ligand.pdb -out debug.obj -image_size 4096 -maxfill -nohetatm`


## Without outline (-nooutline)
![nooutline](https://raw.githubusercontent.com/yamule/SurfStamp-public/master/docs/img/nooutline.png)

`java -jar ../SurfStamp.jar -pdb 3zsj_prot.pdb -nowater -ligand 3zsj_ligand.pdb -out debug.obj -image_size 4096 -maxfill -nohetatm -nooutline`

## Use one letter code (-residue_oneletter)
![oneletter](https://raw.githubusercontent.com/yamule/SurfStamp-public/master/docs/img/oneletter.png)

`java -jar ../SurfStamp.jar -pdb 3zsj_prot.pdb -nowater -ligand 3zsj_ligand.pdb -out debug.obj -image_size 4096 -maxfill -nohetatm -residue_oneletter`


## Stick (like) model (-ligand_cylinder_radius & -ligand_sphere_radius)
![stickmodel like ligand](https://raw.githubusercontent.com/yamule/SurfStamp-public/master/docs/img/stickmodel.png)

`java -jar ../SurfStamp.jar -pdb 3zsj_prot.pdb -nowater -ligand 3zsj_ligand.pdb -out debug.obj -image_size 4096 -maxfill -nohetatm -ligand_cylinder_radius 0.2 -ligand_sphere_radius 0.2`

Please use mtl_template.dat to make ligand untransparent.
## With material template (-mtl_template and -ligand_mtl_template)
![with mtl file](https://raw.githubusercontent.com/yamule/SurfStamp-public/master/docs/img/glossy_mtltemplate.png)

`java -jar ../SurfStamp.jar -pdb 3zsj_prot.pdb -nowater -ligand 3zsj_ligand.pdb -out debug.obj -image_size 4096 -maxfill -nohetatm -mtl_template mtl_template.dat -ligand_mtl_template mtl_template.dat`

## Change letter direction (-targetpoint)
![upsidedown](https://raw.githubusercontent.com/yamule/SurfStamp-public/master/docs/img/upsidedown.png)

`java -jar ../SurfStamp.jar -pdb 3zsj_prot.pdb -nowater -ligand 3zsj_ligand.pdb -out debug.obj -image_size 4096 -maxfill -nohetatm -targetpoint 0,-1000,0`


## Color interaction site (-color_scheme)
Please save following lines as "interaction_site.dat".

> residue=TRP	residue_number=181	background_color=255,0,0	text_color=255,255,255	outline_color=0,0,0

> residue=HIS	residue_number=158	background_color=255,0,0	text_color=255,255,255	outline_color=0,0,0

> residue=VAL	residue_number=172	background_color=255,0,0	text_color=255,255,255	outline_color=0,0,0

> residue=ASN	residue_number=174	background_color=255,0,0	text_color=255,255,255	outline_color=0,0,0

> residue=GLU	residue_number=184	background_color=255,0,0	text_color=255,255,255	outline_color=0,0,0

> residue=ARG	residue_number=162	background_color=255,0,0	text_color=255,255,255	outline_color=0,0,0

> residue=ASN	residue_number=160	background_color=255,0,0	text_color=255,255,255	outline_color=0,0,0

> residue=ARG	residue_number=144	background_color=255,0,0	text_color=255,255,255	outline_color=0,0,0

> residue=ARG	residue_number=186	background_color=255,0,0	text_color=255,255,255	outline_color=0,0,0

![interactionsite](https://raw.githubusercontent.com/yamule/SurfStamp-public/master/docs/img/interactionsite.png)

`java -jar ../SurfStamp.jar -pdb 3zsj_prot.pdb -nowater -ligand 3zsj_ligand.pdb -out debug.obj -image_size 4096 -maxfill -nohetatm -color_scheme interaction_site.dat`


## Extrusion mode (-extrude) + create inner space (-lighteningwall_merge) for 3d printing
![extrusion](https://raw.githubusercontent.com/yamule/SurfStamp-public/master/docs/img/extrusion.png)

`java -jar ../SurfStamp.jar  -pdb 3zsj_prot.pdb -out_stl debug_extrude.stl -lighteningwall_merge -extrude 0.3 -residue_oneletter -font_name Impact -text_weight plain`
