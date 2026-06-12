# Research: sources/gcc/gcc/testsuite/gcc.dg/fail_always_inline2.c

## Purpose
This file is a GCC `gcc.dg` regression test for always_inline diagnostics. The source shape itself is the stimulus, with no extra runtime harness inside the file body.

## Important APIs/Data Structures
- Function `__attribute__()` is a direct compilation or runtime probe.

## Control Flow
The file defines focused helper routines that are compiled or analyzed directly by the DejaGnu harness.

## Dependencies
- Depends primarily on the DejaGnu `gcc.dg` harness and the compiler front end handling this translation unit.

## Integration Points
- Integrated through the `gcc.dg` DejaGnu harness, which interprets embedded `dg-*` comments as the test contract.

## Risks
- Target-specific attributes and layout assumptions make the test sensitive to ABI details and unsupported back ends.

## Test/Build Signals
- No explicit `dg-*` directives are present in the file body; the signal comes from the source shape itself.
