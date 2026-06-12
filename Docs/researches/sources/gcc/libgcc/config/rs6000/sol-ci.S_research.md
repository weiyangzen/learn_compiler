# Research: sources/gcc/libgcc/config/rs6000/sol-ci.S

## Purpose
Provides the opening fragments for Solaris/PowerPC CRT special sections. It seeds constructor, destructor, exception-range, and `.init`/`.fini` entry points that later objects extend.

## Important APIs/Data Structures
- Assembly labels/entrypoints: _ex_text0, _ex_range0, __CTOR_LIST__, __DTOR_LIST__, _init, _fini.

## Control Flow
Control flow is expressed entirely through assembly section fragments and labels such as _ex_text0, _ex_range0, __CTOR_LIST__, __DTOR_LIST__, _init, _fini.

## Dependencies
- This file has no direct C-level dependencies beyond toolchain/assembler support.

## Integration Points
- Assembled into libgcc or CRT objects where the linker concatenates its section fragments with neighboring objects.
- Publishes labels/symbols such as _ex_text0, _ex_range0, __CTOR_LIST__, __DTOR_LIST__, _init, _fini that other startup code, linker scripts, or unwinders rely on.

## Risks
- Assembly is tightly coupled to ABI, relocation, and calling-convention details; small target changes can silently break runtime behavior.

## Test/Build Signals
- Build signal: this file is compiled only for its target/configuration slice, so successful assembly/compilation is an immediate target-support indicator.
