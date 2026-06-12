# Research: sources/gcc/gcc/testsuite/jit.dg/test-restrict-attribute.c
## Purpose
Checks optimization-visible handling of restrict-qualified pointer types created via `gcc_jit_type_get_restrict`.

## Important APIs/Data Structures
Creates restrict-qualified pointer type `pint_restrict_type`, three function parameters `a`, `b`, and `c`, and exported function `t`. Important APIs are `gcc_jit_type_get_restrict`, pointer dereference APIs, and `gcc_jit_block_add_assignment_op`.

## Control Flow
`set_options` forces `-O3`. `create_code` emits `t` that adds `*c` into `*a` and then into `*b`, both through restrict-qualified pointers, and returns void. Validation is purely through assembler scanning.

## Dependencies
Depends on `libgccjit.h` and `harness.h`; target is `x86_64`.

## Integration Points
This file probes type-qualification propagation into optimization and emitted code shape.

## Risks
Restrict handling is optimizer-sensitive. If qualifiers are dropped, load reuse or instruction scheduling may differ from expectations. The file also appears to type `c` as the same restrict pointer type as `a` and `b`, so the test is specifically about JIT type qualifiers rather than strict source-language fidelity.

## Test/Build Signals
The assembler must exist and match the expected two `addl` stores pattern that implies the loaded source value was reused across both updates.
