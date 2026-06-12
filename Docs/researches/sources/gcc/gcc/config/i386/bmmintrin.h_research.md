# Research: sources/gcc/gcc/config/i386/bmmintrin.h

## Purpose
Acts as a hard error stub for the removed SSE5/BMMI intrinsic set.

## Important APIs/Data Structures
- Include guard `_BMMINTRIN_H_INCLUDED`
- Preprocessor error: `SSE5 instruction set removed from compiler`

## Control Flow
There is no executable logic. Inclusion immediately trips a preprocessor error after the guard is established.

## Dependencies
No functional dependencies beyond the preprocessor.

## Integration Points
This header preserves an old include name while making the removal explicit to users and build systems. It prevents stale code from silently compiling against unsupported intrinsics.

## Risks
The only real risk is compatibility pain for downstreams that still include the header. That is intentional, but it means any accidental transitive inclusion is a hard build break.

## Test/Build Signals
The expected signal is failure: compile tests should verify inclusion emits the intended diagnostic and that no unsupported SSE5 API leaks into newer headers.
