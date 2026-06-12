# Research: sources/gcc/gcc/testsuite/gcc.target/s390/preserve-args-2.c

## Purpose
This file is a GCC testsuite compile-only testcase named `preserve-args-2.c` under `sources/gcc/gcc/testsuite/gcc.target/s390`. Its DejaGNU directives make the compiled artifact or runtime result the observable contract. The source comment frames it as This test requires special handling of a GPR which is saved because of -mpreserve-args but not restored. dwarf2cfi used to ICE for this in maybe_record_trace_start. The solution was to introduce a REG_CFA_NORESTORE reg note. Its main purpose is to lock down the reduced regression case kept for `preserve-args-2` so the original GCC bug does not reappear. The concrete callable surface in this file is `baz`. Scenario-shaping options include `-O2 -march=z900 -mpreserve-args`.

## Important APIs/data structures
Defined entry points include `baz`. File-scope objects or declarations include `x`. The builtin surface is `__builtin_expect`.

## Control flow
The source keeps control flow shallow because the final observable result is the generated code or compiler diagnostic, not a rich runtime algorithm. Raw source flow markers include 1 `if` condition(s), 2 `return` site(s). Named functions participating directly are `baz`.

## Dependencies
DejaGNU drives it with mode `compile`. Compiler-option dependencies include `-O2 -march=z900 -mpreserve-args`.

## Integration points
The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, assembler text, tree dumps, and runtime results become the pass/fail interface. Builtins such as `__builtin_expect` connect the source directly to front-end builtin expansion and the S/390 backend patterns that lower them.

## Risks
Another risk is architecture drift: many expectations are valid only for the specific `-march`, ABI, or optimization level embedded in the file. As a reduced PR reproducer, the file can become stale if the bug is fixed by changing code shape rather than semantics; the testcase then needs careful retuning instead of blind updates.

## Test/build signals
Mode: `compile`. Compiler options: `-O2 -march=z900 -mpreserve-args`.
