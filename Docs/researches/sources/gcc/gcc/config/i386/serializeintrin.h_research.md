# Research: sources/gcc/gcc/config/i386/serializeintrin.h

## Purpose
This header exposes the `SERIALIZE` instruction as a single intrinsic wrapper. It belongs to the low-level x86 GPR intrinsic set and must be included through `x86gprintrin.h`.

## Important APIs/Data Structures
The only public API is `_serialize()`, which lowers to `__builtin_ia32_serialize`. There are no custom data structures or auxiliary constants in this file.

## Control Flow
The file is entirely compile-time driven. It rejects direct inclusion, temporarily enables the `serialize` target feature if `__SERIALIZE__` is not already defined, declares the inline wrapper, and restores the previous target options afterward.

## Dependencies
It depends on `_X86GPRINTRIN_H_INCLUDED`, the `__SERIALIZE__` feature macro, and the backend builtin `__builtin_ia32_serialize`.

## Integration Points
This header extends GCC's scalar x86 intrinsic layer with an instruction-ordering primitive. It integrates with the same builtin exposure and lowering path used by nearby files such as `pkuintrin.h` and `rdseedintrin.h`.

## Risks
The file is small, but its instruction has strong ordering semantics, so feature gating and builtin mapping must remain exact. Exposing it on unsupported targets would cause runtime illegal-instruction failures.

## Test/Build Signals
Signals are compile tests for correct inclusion order and feature-pragma behavior, plus execution tests on supported hardware to confirm the intrinsic is emitted and accepted.
