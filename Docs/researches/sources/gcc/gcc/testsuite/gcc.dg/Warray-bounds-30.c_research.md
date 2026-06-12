# Research: sources/gcc/gcc/testsuite/gcc.dg/Warray-bounds-30.c

## Purpose
This file is a GCC testsuite regression case whose primary contract is `compile` for `Warray-bounds-30.c` under DejaGnu. It focuses on front-end, middle-end, or diagnostic stability for a narrow historical bug pattern rather than reusable application logic. The executable surface is centered on test_global_char_array, test_global_int_array, test_global_short_2dim_array, test_local_char_array, test_struct_array_cst. Scenario shaping options include -O2 -Warray-bounds=2 -ftrack-macro-expansion=0.

## Important APIs/data structures
- Function definitions under test: test_global_char_array, test_global_int_array, test_global_short_2dim_array, test_local_char_array, test_struct_array_cst.
- Declared helper or external entry points: sink, MEM_REF.
- Preprocessor fixtures: MAX, MIN, T.
- Struct types: S.

## Control flow
Interesting behavior is reached through test_global_char_array, test_global_int_array, test_global_short_2dim_array, test_local_char_array, test_struct_array_cst. Visible control constructs include 1 `if`.

## Dependencies
Direct includes: "range.h". Externally declared symbols consumed here: sink, MEM_REF. These warning-oriented cases also depend on DejaGnu diagnostic matching, so regex text in comments is part of the effective interface.

## Integration points
`dg-do` directives request compile. `dg-options` supplies -O2 -Warray-bounds=2 -ftrack-macro-expansion=0. `dg-warning` checks expected diagnostics such as subscript -\[0-9\]+ is outside array bounds of .char\\\[1]., subscript -1 is outside array bounds of .char\\\[1]., subscript 1 is outside array bounds of .char\\\[1]., subscript \[0-9\]+ is outside array bounds of .char\\\[1]., subscript -\[0-9\]+ is \(below|outside\) array bounds of .char\\\[1]., subscript -1 is \(below|outside\) array bounds of .char\\\[1]., and 38 more. `dg-skip-if` appears 1 time(s) to gate targets or post-process test results. The testsuite path `sources/gcc/gcc/testsuite/gcc.dg/Warray-bounds-30.c` integrates this file as a directive-driven GCC regression where compile diagnostics, dumps, or runtime behavior are compared against inline expectations.

## Risks
Optimization level is part of the stimulus, so middle-end rewrites can change whether the testcase still exposes the historical bug. Exact diagnostic text and source locations matter, so benign wording changes can require testcase maintenance. Target gating in the directives signals portability differences across back ends, ABIs, or runtime environments. Range and bounds reasoning is the point of the testcase, so analyzer or VRP improvements can legitimately shift expected warnings. Flexible, zero-length, or boundary-sized objects appear in the source, which can expose extension-specific layout differences.

## Test/build signals
Build/test signal summary: 200 source lines, 9173 bytes, 1 `dg-do` markers, 1 `dg-options` markers, 1 `dg-skip-if` markers, 67 `dg-warning` markers, directive-matched diagnostic or compile coverage.
