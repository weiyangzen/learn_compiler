# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/miniloop_2.c

## Purpose
Exercises the SVE lowering path for `miniloop_2.c` and validates the expected instruction selection or ABI behavior. The active DejaGNU mode is `assemble`. Compilation is driven with `-O2 -ftree-vectorize --save-temps -msve-vector-bits=256`.

## Important APIs/Data Structures
- Assembly operations under test: `ld1w` (word SVE load), `st1w` (word store).

## Control Flow
- The translation unit imports companion test code via `miniloop_1.c` and then adds extra scan or runtime checks around that implementation.
- Final `scan-assembler` directives (2 total) define success by requiring or forbidding specific opcodes, addressing modes, or tuple-memory forms.

## Dependencies
- Companion source dependency: `miniloop_1.c`.
- Backend/driver dependency: the test assumes GCC honors the AArch64/SVE-sensitive options `-O2 -ftree-vectorize --save-temps -msve-vector-bits=256`.
- Target gating: `aarch64_asm_sve_ok`.

## Integration Points
- This file integrates with its included implementation by reusing the same function bodies and layering either hardware execution checks or alternate assembly expectations on top.
- Assembler regexes are the final integration point with DejaGNU; they encode the contract between middle-end vectorization decisions and AArch64 code generation.

## Risks
- The expectations are width-sensitive, so fixed-length SVE backend changes can break the test even if scalable behavior remains correct.

## Test/Build Signals
- Mode: `assemble`.
- Options: `-O2 -ftree-vectorize --save-temps -msve-vector-bits=256`.
- Assembler checks: `ld1w`, `st1w` across 2 final scan directives.
