# Research: sources/gcc/libgcc/config/mips/lib1funcs.S

## Purpose
This file currently contributes the MIPS speculation barrier helper used by libgcc. It gives the toolchain a callable barrier sequence even when the surrounding code is MIPS16 and cannot express the required hazard instructions directly.

## Important APIs/Data Structures
The exported symbol is __speculation_barrier. The implementation is conditionally compiled behind macros such as none and deliberately switches to normal MIPS mode with `.set nomips16`.

## Control Flow
The helper issues a memory `sync` when available, then returns through either `jr.hb` or a conservative sequence of `ssnop` words followed by the raw encoding of `jr.hb`. There is no dynamic branching except for ISA-feature selection at compile time.

## Dependencies
It includes `mips16.S` and therefore inherits that file's target guards and assembler settings. The helper also assumes Linux sync emulation on very old MIPS1 Linux configurations.

## Integration Points
Compiler-generated synchronization builtins and hardened code paths can call `__speculation_barrier` when the backend needs a reusable out-of-line barrier.

## Risks
Speculation barriers are architecture-sensitive. A wrong encoding or a wrong assumption about which processors treat `jr` as `jr.hb` would produce a security or correctness issue that is hard to notice in normal testing.

## Test/Build Signals
Successful assembly or compilation into the MIPS libgcc objects is the first signal. Runtime coverage should exercise the corresponding ABI path, such as startup sequencing, soft-float emulation, unwind through a signal frame, or helper calls emitted by the compiler.
