# Research: sources/gcc/gcc/testsuite/gcc.target/s390/htm-nofloat-1.c

## Purpose
This file is a GCC testsuite runtime-and-scan testcase named `htm-nofloat-1.c` under `sources/gcc/gcc/testsuite/gcc.target/s390`. Its DejaGNU directives make the compiled artifact or runtime result the observable contract. The source comment frames it as __builtin_tbegin has to emit clobbers for all FPRs since the tbegin instruction does not automatically preserves them. If the transaction body is fully contained in a function the backend tries after reload to get rid of the FPR save/restore operations triggered by the clobbers. This testcase failed since the backend was able to get rid of all FPR saves/restores and since these were the only stack operations also of the entire stack space. So even the save/restore of the stack pointer was omitted in the end. However, since the frame layout has been fixed before, the prologue still generated the stack pointer decrement making foo return with a modified stack pointer. Its main purpose is to lock down the `tbegin_nofloat` transactional mode and the backend restrictions it imposes on floating-point state. The concrete callable surface in this file is `__attribute__`, `main`. Scenario-shaping options include `-O3 -march=zEC12 -mzarch --save-temps`.

## Important APIs/data structures
Defined entry points include `__attribute__`, `main`. The builtin surface is `__builtin_tbegin`, `__builtin_tend`. Macro-generated API or testcase scaffolding comes from `GET_STACK_POINTER(SP)`, `GET_STACK_POINTER(old_sp)`, `GET_STACK_POINTER(new_sp)`. Supporting local macros include `GET_STACK_POINTER`. GCC attributes participating in semantics include `noinline`.

## Control flow
The file usually drives one or more helper functions from `main`, then uses `assert`, `__builtin_abort`, or a returned status code to turn backend behavior into a runtime pass/fail result. Macro expansion through `GET_STACK_POINTER` creates repeated test instances without duplicating handwritten control flow. Raw source flow markers include 2 `if` condition(s), 1 `return` site(s). Named functions participating directly are `__attribute__`, `main`. After compilation, DejaGNU finishes the control-flow contract by scanning for artifacts such as `\tstd\t`, `\tld\t`.

## Dependencies
DejaGNU drives it with mode `run`. Target gating depends on effective-target checks such as `htm`. Compiler-option dependencies include `-O3 -march=zEC12 -mzarch --save-temps`. It also depends on GCC correctly parsing attributes such as `noinline`. The HTM cases also depend on `htmintrin.h` and on a target configuration whose `-march` level exposes the transactional-execution builtins being tested.

## Integration points
The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, assembler text, tree dumps, and runtime results become the pass/fail interface. Its strongest backend integration point is artifact scanning for `\tstd\t`, `\tld\t`, which ties the test directly to S/390 lowering details. Builtins such as `__builtin_tbegin`, `__builtin_tend` connect the source directly to front-end builtin expansion and the S/390 backend patterns that lower them. Attribute handling through `noinline` is part of the integration surface.

## Risks
The biggest regression risk is brittleness in exact scan strings: legitimate backend cleanups can still break the test if they rename, reorder, or slightly reformatted the expected instructions. Another risk is architecture drift: many expectations are valid only for the specific `-march`, ABI, or optimization level embedded in the file. Floating-point and transactional tests are especially sensitive to subtle semantic changes because they are checking backend lowering that must preserve architectural side effects, condition codes, or exception behavior.

## Test/build signals
Mode: `run`. Target gates: `htm`. Compiler options: `-O3 -march=zEC12 -mzarch --save-temps`. Final checks: `scan-assembler-not "\tstd\t"`, `scan-assembler-not "\tld\t"`. Assembler or dump expectations mention `\tstd\t`, `\tld\t`.
