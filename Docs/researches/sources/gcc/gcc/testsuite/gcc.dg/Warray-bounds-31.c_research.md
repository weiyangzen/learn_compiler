# Research: sources/gcc/gcc/testsuite/gcc.dg/Warray-bounds-31.c

## Purpose
This file is a GCC testsuite regression case whose primary contract is `compile` for `Warray-bounds-31.c` under DejaGnu. It focuses on front-end, middle-end, or diagnostic stability for a narrow historical bug pattern rather than reusable application logic. The executable surface is centered on narrow_direct_cst, narrow_ptr_deref_cst, narrow_ptr_index_cst, narrow_direct_range, narrow_ptr_deref_range, narrow_ptr_index_range. Scenario shaping options include -O2 -Warray-bounds -ftrack-macro-expansion=0.

## Important APIs/data structures
- Function definitions under test: narrow_direct_cst, narrow_ptr_deref_cst, narrow_ptr_index_cst, narrow_direct_range, narrow_ptr_deref_range, narrow_ptr_index_range.
- Declared helper or external entry points: sink.
- Preprocessor fixtures: MAX, MIN, S1, S3, S7, S8, and 2 more.

## Control flow
Interesting behavior is reached through narrow_direct_cst, narrow_ptr_deref_cst, narrow_ptr_index_cst, narrow_direct_range, narrow_ptr_deref_range, narrow_ptr_index_range. Statement-level control flow is deliberately shallow to isolate one compiler behavior.

## Dependencies
Direct includes: "range.h". Externally declared symbols consumed here: sink. These warning-oriented cases also depend on DejaGnu diagnostic matching, so regex text in comments is part of the effective interface.

## Integration points
`dg-do` directives request compile. `dg-options` supplies -O2 -Warray-bounds -ftrack-macro-expansion=0. `dg-warning` checks expected diagnostics such as array subscript -\[0-9\]+ is below array bounds of .char\\\[2]" "bug 86611" { xfail lp64, array subscript -1 is below array bounds of .char\\\[2], array subscript 2 is above array bounds of .char\\\[2], array subscript \[0-9\]+ is above array bounds of .char\\\[2], array subscript -\[0-9\]+ is below array bounds of .char\\\[2], array subscript 3 is above array bounds of .char\\\[2], and 41 more. The testsuite path `sources/gcc/gcc/testsuite/gcc.dg/Warray-bounds-31.c` integrates this file as a directive-driven GCC regression where compile diagnostics, dumps, or runtime behavior are compared against inline expectations.

## Risks
Optimization level is part of the stimulus, so middle-end rewrites can change whether the testcase still exposes the historical bug. Exact diagnostic text and source locations matter, so benign wording changes can require testcase maintenance. Range and bounds reasoning is the point of the testcase, so analyzer or VRP improvements can legitimately shift expected warnings. Flexible, zero-length, or boundary-sized objects appear in the source, which can expose extension-specific layout differences.

## Test/build signals
Build/test signal summary: 248 source lines, 10109 bytes, 1 `dg-do` markers, 1 `dg-options` markers, 64 `dg-warning` markers, directive-matched diagnostic or compile coverage.
