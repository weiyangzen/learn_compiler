# Research: sources/gcc/gcc/testsuite/gcc.dg/Wstringop-overflow-38.c

## Purpose
Verify that non-constant offsets don't suppress warnings in cases when the size of the access alone makes it invalid, regardless of the offset value. Also verify that writing into unknown objects through pointers (or pointer members) doesn't trigger warnings. It exercises raw memory built-ins within a compile-only DejaGnu testcase so GCC's object-size and range reasoning keeps the expected warning behavior.

## Important APIs/Data Structures
- Calls under test: `pointers`, `memcpy`, `memset`, `nowarn_copy_read_pointed_obj_plus_cst`, `nowarn_copy_read_pointed_obj_plus_var`, `warn_copy_read_pointer_plus_cst`, `warn_copy_read_pointer_plus_var`, `nowarn_copy_write_pointed_obj_plus_cst`, `nowarn_copy_write_pointed_obj_plus_var`, `warn_copy_write_pointer_plus_cst`, `warn_copy_write_pointer_plus_var`, `nowarn_set_pointed_obj_plus_cst`
- Local test entry points: `nowarn_copy_read_pointed_obj_plus_cst`, `nowarn_copy_read_pointed_obj_plus_var`, `warn_copy_read_pointer_plus_cst`, `warn_copy_read_pointer_plus_var`, `nowarn_copy_write_pointed_obj_plus_cst`, `nowarn_copy_write_pointed_obj_plus_var`, `warn_copy_write_pointer_plus_cst`, `warn_copy_write_pointer_plus_var`, `nowarn_set_pointed_obj_plus_cst`, `nowarn_set_pointed_obj_plus_var`, `warn_set_pointer_plus_cst`, `warn_set_pointer_plus_var`
- Key aggregate types: `struct Xp`, `struct Xa`

## Control Flow
- Each function is a minimal straight-line harness ending at the built-in or assignment that should warn, should not warn, or should emit notes.
- DejaGnu annotations encode the oracle inline, combining `warning` expectations with the exact statement being validated.

## Dependencies
- Depends on DejaGnu directives such as `dg-do`, `dg-options`, and inline `dg-warning`/`dg-bogus`/`dg-message` markers interpreted by the GCC testsuite harness.
- Relies on GCC built-ins/libc-shaped declarations for `memcpy`, `memset`, because warning logic is attached to those calls or their inferred object sizes.

## Integration Points
- Integrates with GCC warning passes that reason about object bounds, string lengths, and destination offsets under the compilation flags `-O1 -Wall -Wno-array-bounds`.
- Exercises front-end `access` attributes feeding middle-end diagnostics for user-defined functions, which connects declaration metadata to warning emission.

## Risks
- A second risk is false negatives: if object-size propagation, PHI merging, or allocation-range tracking weakens, the expected overflow warnings disappear.

## Test/Build Signals
- Build signal: compile-only testcase, no runtime phase, with effective coverage driven by `-O1 -Wall -Wno-array-bounds` in the file header.
- Diagnostic signal: 7 expected warnings, 0 guarded bogus-warning checks, and 0 expected notes/messages.
- Entry-point signal: coverage is distributed across helper functions such as `nowarn_copy_read_pointed_obj_plus_cst`, `nowarn_copy_read_pointed_obj_plus_var`, `warn_copy_read_pointer_plus_cst`, `warn_copy_read_pointer_plus_var`, `nowarn_copy_write_pointed_obj_plus_cst`, `nowarn_copy_write_pointed_obj_plus_var`.
- Harness signal: success means the testsuite matches each inline `dg-*` directive exactly; wording changes in warning text can fail the test even when analysis remains conceptually correct.
