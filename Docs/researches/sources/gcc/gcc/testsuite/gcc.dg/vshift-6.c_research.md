# Research: sources/gcc/gcc/testsuite/gcc.dg/vshift-6.c

## Purpose
This compile-only GCC testsuite case checks vector shift-count diagnostics for constant and folded shift expressions at element-width boundaries.

## Important APIs/Data Structures
- Named functions in the file include `test1qi`, `test1hi`, `test1si`; they are small by design and mostly serve as harness entry points for one regression scenario each.
- `test1qi` is a narrow helper that exercises one operand shape or call site and relies on inline `dg-*` annotations for the expected outcome.
- `test1hi` is a narrow helper that exercises one operand shape or call site and relies on inline `dg-*` annotations for the expected outcome.
- `test1si` is a narrow helper that exercises one operand shape or call site and relies on inline `dg-*` annotations for the expected outcome.

## Control Flow
`switch` statements are used to pin constant cases to specific diagnostics or CFG shapes.

## Dependencies
- No external headers are required; the test mostly depends on builtin GCC syntax, target hooks, or forward declarations.
- Compiler features under test include `GCC attributes`, `vector mode extensions`.

## Integration Points
- The file plugs into the standard GCC testsuite harness and encodes its acceptance criteria directly in DejaGnu directives and inline annotations.

## Risks
- The test is small, but its compactness means tiny parser or optimizer changes can flip the expected result immediately.

## Test/Build Signals
- `{ dg-do compile }`
- `{ dg-options "-Wshift-count-negative -Wshift-count-overflow" }`
- Inline expectation markers: warnings=12.
