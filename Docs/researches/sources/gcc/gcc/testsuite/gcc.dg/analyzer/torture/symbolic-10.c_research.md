# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/torture/symbolic-10.c

## Purpose
Verify that -fanalyzer considers that mmfs escapes when passing either: (mmfs + i) and (&mmfs[i]) to an external function (for symbolic i). It primarily checks analyzer diagnostics or symbolic-state handling on a small, targeted C fragment. The scenario is decomposed across 4 helper/test functions.

## Important APIs/Data Structures
Functions under test: long test__init_via_ptr_arith__read_via_array_idx(int i); long test__init_via_array_idx__read_via_ptr_arith(int i); long test__ptr_arith_for_both(int i); long test__array_idx_for_both(int i). Type aliases: typedef struct s_mmfile { char *ptr; long size; } mmfile_t. Named structs/unions/enums referenced: struct s_mmfile.

## Control Flow
Defines 4 function(s): test__init_via_ptr_arith__read_via_array_idx, test__init_via_array_idx__read_via_ptr_arith, test__ptr_arith_for_both, test__array_idx_for_both. Observable branching/iteration constructs: return x4.

## Dependencies
Dependencies are deliberately sparse so the test isolates one compiler feature with minimal ambient context.

## Integration Points
Expected diagnostics are embedded inline through DejaGnu markers: dg-bogus. Integration is with the analyzer regression suite, so state transitions such as allocation, frees, unknown calls, and taint matter more than final machine code.

## Risks
The harness often matches exact diagnostics, so wording or reporting-location changes can produce false negatives even when semantics stay correct.

## Test/Build Signals
Signal summary: warnings=0, errors=0, bogus-checks=4, messages=0, final-scans=0, target-requirements=0, option-blocks=0, skip-rules=0.
