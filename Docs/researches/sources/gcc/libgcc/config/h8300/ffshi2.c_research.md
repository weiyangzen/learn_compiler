# Research: sources/gcc/libgcc/config/h8300/ffshi2.c

## Purpose
Implements find-first-set with the usual one-based libgcc convention. GCC emits these helpers on H8/300 targets when the target lacks a direct instruction or inline expansion for the requested operation.

## Important APIs/Data Structures
- The file exports one libgcc helper symbol matching the operation name.
- Each implementation uses a simple loop over the 16 bit positions.
- Return conventions follow libgcc expectations for the specific helper.

## Control Flow
The functions use straight-line C loops that scan the relevant bit positions and return the derived count, position, or parity value.

## Dependencies
These sources are self-contained apart from the helper symbol naming contract expected by GCC.

## Integration Points
They integrate as the libgcc fallback implementations for HImode bit operations on H8/300.

## Risks
The all-zero return convention and the hardcoded 16-bit width are the main semantic assumptions to preserve.

## Test/Build Signals
Build signal is trivial compilation into libgcc. Runtime signal is small truth-table coverage over zero, powers of two, all-ones, and mixed sparse values.
