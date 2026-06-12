# Research: sources/gcc/gcc/testsuite/gcc.target/rx/mjsr.c

## Purpose
This compile-only RX test focuses on RX long-call generation and uses testsuite directives to verify
backend behavior instead of program output. The source drives the backend through helper routines
such as bar, test.

## Important APIs/Data Structures
Defined functions: bar, test. Standalone declarations/prototypes: foo, baz, realloc, bar. File-scope
state or declarations include struct D *, int *, struct D **, int *, int **), int asi, n_points,
struct C *seg, asi = seg_map[active_segs[i]].

## Control Flow
There is no harness-driven runtime path; control flow exists only to shape GCC's optimizer and
instruction selector. The translation unit defines 2 function(s), with prominent entry points bar,
test. Visible branching/loop structure includes 4 `if` occurrence(s), 4 `for` occurrence(s), 2
`while` occurrence(s). Return statements appear 2 time(s), which is typical for concise backend
probes.

## Dependencies
Build-time gating comes from directives such as { dg-options "-O2 -mjsr" }.

## Integration Points
The file integrates with GCC's DejaGnu-driven testsuite for the RX backend and relies on target
command-line options embedded in the source.

## Risks
The test is brittle against harmless instruction spelling changes, scheduler differences, or
optimizer rewrites that preserve semantics. Compile-only coverage can miss runtime miscompiles or
ABI breakage if assembly shape still matches the expected regex.

## Test/Build Signals
DejaGnu directives present: { dg-do compile }; { dg-options "-O2 -mjsr" }; { dg-final { scan-
assembler-not "bsr" } }. The file contains negative assembly assertions, so forbidden patterns are
as important as required ones.
