# Research: sources/gcc/libgcc/config/sparc/crti.S

## Purpose
Provides the SPARC CRT prologue fragments for `.init` and `.fini`, establishing the synthetic function entry/stack setup that other startup objects extend.

## Important APIs/Data Structures
- Assembly labels/entrypoints: _init, _fini.

## Control Flow
Control flow is expressed entirely through assembly section fragments and labels such as _init, _fini.

## Dependencies
- This file has no direct C-level dependencies beyond toolchain/assembler support.

## Integration Points
- Assembled into libgcc or CRT objects where the linker concatenates its section fragments with neighboring objects.
- Publishes labels/symbols such as _init, _fini that other startup code, linker scripts, or unwinders rely on.

## Risks
- Assembly is tightly coupled to ABI, relocation, and calling-convention details; small target changes can silently break runtime behavior.

## Test/Build Signals
- Build signal: this file is compiled only for its target/configuration slice, so successful assembly/compilation is an immediate target-support indicator.
- Test signal: startup/shutdown regressions show up as process initialization failures, constructor/destructor ordering bugs, or profiling hook misbehavior.
