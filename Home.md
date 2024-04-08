![DEReK_banner_small](https://github.com/zachary-hawk/DEReK/assets/49620548/806f8ed0-42d6-40cc-ae5e-cc6f43076145)

INTRODUCTION
============
DEReK is a tool for playing around with quantum mechanics. It is at its heart a toy project for me, but it also aims to be a simple tool for probing the principles underpinning condensed matter. My hope is that this will be a fully functioning density functional theory (DFT) code, however accuracy cannot be guaranteed. A key difference between this and major codes is that it purposely does not contain a way to represent atoms (like gaussian bases or pseudopotentials), it is intended for experimenting with the way electrons interact with simple potentials - seeing the effects of finite barriers or old-school things like jellium. 

While this is a simple version of generally accessible DFT codes, the user will still need a fairly high level of understanding of quantum mechanics and DFT, a "Gifted Amateur" to quote my former supervisor, [Prof. Tom Lancaster](https://www.durham.ac.uk/staff/tom-lancaster/). 

Code Structure 
--------------
DEReK is a module program that has MPI parallelisation built into the bones of the code. 