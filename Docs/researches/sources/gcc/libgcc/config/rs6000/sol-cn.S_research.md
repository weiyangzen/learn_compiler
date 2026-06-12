# Research: sources/gcc/libgcc/config/rs6000/sol-cn.S

## Purpose
Provides the closing CRT fragments paired with `sol-ci.S` on Solaris/PowerPC. It terminates constructor/destructor lists, emits default exception registration symbols, and closes the `_init`/`_fini` functions.

## Important APIs/Data Structures
- Assembly labels/entrypoints: __CTOR_END__, __DTOR_END__, _ex_text1, _ex_range1.

## Control Flow
Control flow is expressed entirely through assembly section fragments and labels such as __CTOR_END__, __DTOR_END__, _ex_text1, _ex_range1.

## Dependencies
- This file has no direct C-level dependencies beyond toolchain/assembler support.

## Integration Points
- Assembled into libgcc or CRT objects where the linker concatenates its section fragments with neighboring objects.
- Publishes labels/symbols such as __CTOR_END__, __DTOR_END__, _ex_text1, _ex_range1 that other startup code, linker scripts, or unwinders rely on.

## Risks
- Assembly is tightly coupled to ABI, relocation, and calling-convention details; small target changes can silently break runtime behavior.

## Test/Build Signals
- Build signal: this file is compiled only for its target/configuration slice, so successful assembly/compilation is an immediate target-support indicator.
