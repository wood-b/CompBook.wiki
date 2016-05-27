# Summary
The goal of this work is to determine the local environment surrounding a magnesium ion in poly(ethylene oxide).

## Section A: Short PEO Oligomer relaxation

### Subsec 1: ID -> [1A1](https://github.com/wood-b/CompBook/blob/master/project1/sectA/PEO7relax_1A1.markdown)
Qchem relaxation of a N=7 PEO chain in vacuum.

### Subsec 2: ID -> [1A2](https://github.com/wood-b/CompBook/blob/master/project1/sectA/PEO7Mg_geo_1A2.markdown)
Determine optimized geometry of one PEO N=7 oligomer and Mg+2 in vacuum.

### Subsec 3: ID -> [1A3](https://github.com/wood-b/CompBook/blob/master/project1/sectA/cageMg_1A3.markdown) 
Try to converge a new system where the Mg ion can potentially coordinate with 6 oxygens

### Subsec 4: ID -> [1A4](https://github.com/wood-b/CompBook/blob/master/project1/sectA/PEOstrands_geo_1A4.markdown)
Continuation of 1A3, relaxation of 4 short PEO strands. Also, trial run on NERSC. 

#### subsubsec 4a: ID -> [1A4a]
Although 1A4 didn't finish the geo optimization before it hit the 2 hour wall time, 1A4a will take the last set of atomic positions and restart the job using HF exchange and no correlation 

## Section B: Building a polymer melt using polymatic

### Subsec 1: ID -> [1B1]
Determine optimized geometry for PEO monomer in vacuum.

### Ideas and to-do list
The 1A2 system is proving difficult to converge for reasons listed in the markdown file, and I'm not sure the structure data will be all that useful. There really needs to be a systematic study of chain length and the resulting structure. 

- [ ] build a polymer system using polymatic on NERSC
- [ ] build a single chain using polymer modeler from nano hub
- [ ] improve upon the cage idea (determine if Mg prefers tetra or octahedral coordination)

## Section C: Rotational Isomeric State (RIS) Model
* Single PEO Chain
* Written functionally in C++
* Project was abandoned for object oriented programming

## Section D: Rotational Isomeric State (RIS) Model C-C-O monomer
* Single PEO Chain
* hydrogens can be added (2/2/16 only works for N57 polymer due to chain end H) 
* Object Oriented C++
* Data analysis in Python

### To-do list (1/6/16)
- [x] add hydrogens
- [x] write Lammps input file
- [ ] rewrite const class to allow for variable sigma values

## Section E:  Rotational Isomeric State (RIS) Model C-0-C Borodin monomer
* Single PEO Chain
* Neutral chain charge when using Borodin's fitted charges

## lammps1 -> Molecular Dynamics
* lammps input script (in.____)
* lammps data file (data.____)
* lammps dump files (df.____)
* VMD pdf file (____.psf)

### Pre Processing
* Tcl script to generate lammps input via VMD topo tools 
* Bash script to correct lammps data file

### To-do list (2/17/16)
- [x] write Lammps input with Borodin parameters
- [x] try using minimization to move overlapping atoms
- [x] use soft potential then Borodin potential

## lammpsSC single chain

### This folder should contain everything to take a Borodin single chain xyz file and run MD simulations in lammps

* pre processing
* Simulation input files
* post processing



 