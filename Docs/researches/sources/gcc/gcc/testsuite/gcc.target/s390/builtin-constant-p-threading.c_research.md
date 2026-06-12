# Research: sources/gcc/gcc/testsuite/gcc.target/s390/builtin-constant-p-threading.c

## Purpose
This compile-only s390 test focuses on s390 constant propagation into builtins and uses testsuite
directives to verify backend behavior instead of program output. The source drives the backend
through helper routines such as ledtrig_cpu.

## Important APIs/Data Structures
Defined functions: ledtrig_cpu. Standalone declarations/prototypes: volatile, __atomic_add_const,
__atomic_add, atomic_add. File-scope state or declarations include int counter, int old, : "cc",
"memory"). Target or libc/compiler builtins used here include __builtin_constant_p.
Attributes/annotations affecting codegen: __attribute__.

## Control Flow
There is no harness-driven runtime path; control flow exists only to shape GCC's optimizer and
instruction selector. The translation unit defines 1 function(s), with prominent entry points
ledtrig_cpu. Visible branching/loop structure includes 1 `if` occurrence(s). Return statements
appear 2 time(s), which is typical for concise backend probes.

## Dependencies
Build-time gating comes from directives such as { dg-options "-O2 -march=z196 -mzarch" }. Successful
compilation also depends on the backend exposing the referenced builtin entry points and target
feature sets.

## Integration Points
The file integrates with GCC's DejaGnu-driven testsuite for the s390 backend and relies on target
command-line options embedded in the source.

## Risks
Compile-only coverage can miss runtime miscompiles or ABI breakage if assembly shape still matches
the expected regex. Volatile objects or inline asm are used to pin backend behavior, which increases
sensitivity to calling convention and register allocator changes. Backend builtin renaming or
altered expansion semantics would invalidate the intended coverage quickly.

## Test/Build Signals
DejaGnu directives present: { dg-do compile }; { dg-options "-O2 -march=z196 -mzarch" }.
