# Research: sources/cmake/Source/cmGetPipes.h

## Purpose

This header declares the portable `cmGetPipes` helper used to create a pipe pair.

## Important APIs And Data Structures

- `int cmGetPipes(int* fds);`
- The API contract is intentionally minimal: caller provides space for two descriptors and receives a libuv-style status code.

## Control Flow

There is no implementation logic in this header.

## Dependencies

The header has no includes beyond the license/pragma boilerplate, reflecting the simplicity of the declaration.

## Integration Points

- Included by process-management or utility code that needs a platform-independent pipe creation helper.
- Implemented by the companion `.cxx` file with per-platform branches.

## Risks

- Minimal; most risk lives in the implementation rather than the declaration.

## Test/Build Signals

- Compile integration confirms that the declaration is visible without dragging extra headers into callers.
- Runtime validation belongs to the implementation tests.
