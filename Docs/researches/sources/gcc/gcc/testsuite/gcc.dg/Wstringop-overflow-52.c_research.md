# Research: sources/gcc/gcc/testsuite/gcc.dg/Wstringop-overflow-52.c

## Purpose
PR middle-end/97023 - missing warning on buffer overflow in chained mempcpy Verify that writes by built-in functions to objects through pointers returned by ordinary (non-built-int) function are assumed to point to the beginning of objects. It exercises raw memory built-ins within a compile-only DejaGnu testcase so GCC's object-size and range reasoning keeps the expected warning behavior.

## Important APIs/Data Structures
- Calls under test: `ordinary`, `memcpy`, `memset`, `sink`, `retptr`, `retstruct`, `nowarn_ptr`
- Local test entry points: `nowarn_ptr`
- Key aggregate types: `struct S`
- Local helper includes: `range.h`

## Control Flow
- `sink`/escape calls keep intermediates live so the optimizer cannot trivially fold away the object or store sequence under test.
- DejaGnu annotations encode the oracle inline, combining `warning` expectations with the exact statement being validated.

## Dependencies
- Depends on DejaGnu directives such as `dg-do`, `dg-options`, and inline `dg-warning`/`dg-bogus`/`dg-message` markers interpreted by the GCC testsuite harness.
- Uses local testsuite helpers: `range.h`.
- Relies on GCC built-ins/libc-shaped declarations for `memcpy`, `memset`, because warning logic is attached to those calls or their inferred object sizes.

## Integration Points
- Integrates with GCC warning passes that reason about object bounds, string lengths, and destination offsets under the compilation flags `-O2`.

## Risks
- A second risk is false negatives: if object-size propagation, PHI merging, or allocation-range tracking weakens, the expected overflow warnings disappear.

## Test/Build Signals
- Build signal: compile-only testcase, no runtime phase, with effective coverage driven by `-O2` in the file header.
- Diagnostic signal: 1 expected warnings, 0 guarded bogus-warning checks, and 0 expected notes/messages.
- Entry-point signal: coverage is distributed across helper functions such as `nowarn_ptr`.
- Harness signal: success means the testsuite matches each inline `dg-*` directive exactly; wording changes in warning text can fail the test even when analysis remains conceptually correct.
