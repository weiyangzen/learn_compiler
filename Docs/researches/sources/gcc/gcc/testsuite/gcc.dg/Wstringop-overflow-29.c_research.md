# Research: sources/gcc/gcc/testsuite/gcc.dg/Wstringop-overflow-29.c

## Purpose
PR middle-end/91582 - missing heap overflow detection for strcpy Verify calls via function pointers. It exercises allocated object size tracking within a compile-only DejaGnu testcase so GCC's object-size and range reasoning keeps the expected warning behavior.

## Important APIs/Data Structures
- Calls under test: `__attribute__`, `alloc_size`, `allocfn_t`, `sink`, `direct_call`, `allocfn`, `local_ptr_call`, `ptr`, `global_ptr_call`, `global_ptr_array_call`, `member_ptr_call`, `ptralloc`
- Local test entry points: `direct_call`, `local_ptr_call`, `global_ptr_call`, `global_ptr_array_call`, `member_ptr_call`
- Key aggregate types: `struct S`
- Attributes/macros steering analysis: `alloc_size (1`

## Control Flow
- `sink`/escape calls keep intermediates live so the optimizer cannot trivially fold away the object or store sequence under test.
- DejaGnu annotations encode the oracle inline, combining `message`, `warning` expectations with the exact statement being validated.

## Dependencies
- Depends on DejaGnu directives such as `dg-do`, `dg-options`, and inline `dg-warning`/`dg-bogus`/`dg-message` markers interpreted by the GCC testsuite harness.
- Attribute metadata is part of the dependency surface because GCC front-end annotations feed later object-size diagnostics.

## Integration Points
- Integrates with GCC warning passes that reason about object bounds, string lengths, and destination offsets under the compilation flags `-O2 -Wall -Wno-array-bounds -ftrack-macro-expansion=0`.
- Also checks note emission, not just the primary warning, so callers can trace which concrete object or offset GCC selected.

## Risks
- A second risk is false negatives: if object-size propagation, PHI merging, or allocation-range tracking weakens, the expected overflow warnings disappear.

## Test/Build Signals
- Build signal: compile-only testcase, no runtime phase, with effective coverage driven by `-O2 -Wall -Wno-array-bounds -ftrack-macro-expansion=0` in the file header.
- Diagnostic signal: 5 expected warnings, 0 guarded bogus-warning checks, and 5 expected notes/messages.
- Entry-point signal: coverage is distributed across helper functions such as `direct_call`, `local_ptr_call`, `global_ptr_call`, `global_ptr_array_call`, `member_ptr_call`.
- Harness signal: success means the testsuite matches each inline `dg-*` directive exactly; wording changes in warning text can fail the test even when analysis remains conceptually correct.
