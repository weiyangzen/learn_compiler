# Research: sources/gcc/gcc/testsuite/objc.dg/gnu-encoding/generate-random.c

## Purpose
This file is the non-reentrant pseudo-random generator used by the struct-layout generator. The testsuite vendors it so generated cases use deterministic host-independent data rather than libc-specific `random()` behavior.

## Important APIs/data structures
C helpers or runtime shims: `generate_srandom`, `generate_initstate`, `generate_setstate`, `generate_random`. Important macros/constants: `TYPE_0`, `BREAK_0`, `DEG_0`, `SEP_0`, `TYPE_1`, `BREAK_1`, `DEG_1`, `SEP_1`, `TYPE_2`, `BREAK_2`, `DEG_2`, `SEP_2`, and 9 more.

## Control flow
Executable control flow lives in the helper functions defined here. The main routines are `generate_srandom`, `generate_initstate`, `generate_setstate`, `generate_random`.

## Dependencies
Local headers: `generate-random.h`. System headers: `<limits.h>`, `<stdlib.h>`. Key macros: `TYPE_0`, `BREAK_0`, `DEG_0`, `SEP_0`, `TYPE_1`, `BREAK_1`, `DEG_1`, `SEP_1`, `TYPE_2`, `BREAK_2`, and 10 more.

## Integration points
The file feeds the GNU Objective-C encoding regression suite, either as a generator input, a runtime helper, or a common support header for generated tests.

## Risks
Key risks are macro-heavy compatibility code is sensitive to header-order and target-macro differences.

## Test/build signals
These sources are not tests by themselves; their signal is whether the struct-layout generator produces deterministic output across hosts.
