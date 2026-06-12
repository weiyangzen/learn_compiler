# Research: sources/gcc/gcc/testsuite/gcc.dg/debug/dwarf2/dwarf2-3.c

## Purpose
This file is a GCC testsuite case for DWARF debug-info emission. It uses struct definitions and references to keep the stimulus small while forcing the compiler to exercise the `dwarf2-3.c` scenario.

## Important APIs/Data Structures
- Named types: struct point
- Function definitions: main

## Control Flow
The file defines 1 function(s) and each body is essentially straight-line, using the declarations solely to force compilation and debug emission.

## Dependencies
- Local includes within the listed subset: sources/gcc/gcc/testsuite/gcc.dg/debug/dwarf2/dwarf2-3.h
- Depends on GCC testsuite `dg-*` machinery to compile the file with specific options and validate the result.

## Integration Points
- Targets DWARF/debug emission, so its real integration point is the front-end to debug-writer pipeline rather than program execution.
- Cross-file integration is limited to the listed sibling headers; include order and visibility are part of the tested contract.

## Risks
- The reduced cross-file setup means subtle include-order or forward-declaration changes can invalidate the intended scenario quickly.

## Test/Build Signals
- /* { dg-do compile } */
- /* { dg-options "-gdwarf" } */
