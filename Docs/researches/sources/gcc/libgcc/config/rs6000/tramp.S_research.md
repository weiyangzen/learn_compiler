# Research: sources/gcc/libgcc/config/rs6000/tramp.S

## Purpose
Implements nested-function trampoline support for PowerPC libgcc. It copies a template trampoline to executable stack memory, patches in the target function and static chain, and flushes instruction/data caches before use.

## Important APIs/Data Structures
- Assembly labels/entrypoints: trampoline_initial, .LCF0, .Lmove, .Lcache, .Labort, .LC0.
- Included headers: "ppc-asm.h", "config.h".

## Control Flow
1. `trampoline_initial` defines the in-memory code template with placeholders for the callee and static chain.
2. `__trampoline_setup` validates the caller-provided buffer size, copies the template word-by-word, patches the placeholders, then flushes I-cache and D-cache lines.
3. On failure it branches to `abort`, using target-specific long-call/PIC sequences when needed.

## Dependencies
- Direct headers: "ppc-asm.h", "config.h".

## Integration Points
- Assembled into libgcc or CRT objects where the linker concatenates its section fragments with neighboring objects.
- Publishes labels/symbols such as trampoline_initial, .LCF0, .Lmove, .Lcache, .Labort, .LC0 that other startup code, linker scripts, or unwinders rely on.

## Risks
- Assembly is tightly coupled to ABI, relocation, and calling-convention details; small target changes can silently break runtime behavior.

## Test/Build Signals
- Build signal: this file is compiled only for its target/configuration slice, so successful assembly/compilation is an immediate target-support indicator.
