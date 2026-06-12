# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/pcs/struct_2_128.c

## Purpose
This is the main runtime `struct_2_*` aggregate ABI test at 128-bit SVE width. It defines a sequence of progressively harder structures that mix fixed-size SVE vectors, predicates, nesting, alignment, arrays, packed members, and memcpy-style passthroughs, then checks that GCC classifies and transports each aggregate correctly.

## Important APIs/Data Structures
Important data structures are `pst1` through later `pst*` records defined in the file, plus asm stubs such as `make_pst*_asm`, `passthru_pst*_asm`, and special register-placement helpers like `passthru_pst2_x0_asm`. The test infrastructure relies heavily on `struct.h`, `CLEANSE`, and validators such as `test_pst*` and `consume_pst*`.

## Control Flow
Control flow is organized as a scripted battery of `run_pst*_tests` helpers. Each helper builds a golden aggregate in assembly or C, checks it directly, feeds it through dereference and passthrough paths, and aborts on the first field mismatch. `main` is effectively the concatenation of those subtests.

## Dependencies
Dependencies are `struct.h`, little-endian 128-bit SVE hardware, SVE intrinsics for comparison and predicate construction, and `.variant_pcs` assembly support. Includes: struct.h. Directives: { dg-do run { target { aarch64_sve128_hw } } }; { dg-require-effective-target aarch64_little_endian }; { dg-options "-msve-vector-bits=128" }

## Integration Points
This file is a broad integration point between fixed-size SVE type layout, nested-aggregate classification, stack versus register passing, and hand-written variant PCS entry points. The wrapper files `struct_2_256.c`, `struct_2_512.c`, `struct_2_1024.c`, and `struct_2_2048.c` reuse the same logic at larger widths.

## Risks
The breadth of coverage makes the file powerful but brittle. Small ABI changes in alignment, member packing, or register assignment can invalidate many subtests at once, and the hand-written assembly stubs must stay in exact agreement with the C structure layout.

## Test/Build Signals
Test signals are `dg-do run`, little-endian gating, `-msve-vector-bits=128`, and extensive `__builtin_abort` checks spread across multiple helper groups. File directives: { dg-do run { target { aarch64_sve128_hw } } }; { dg-require-effective-target aarch64_little_endian }; { dg-options "-msve-vector-bits=128" }

