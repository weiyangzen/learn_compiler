# Research: sources/gcc/gcc/testsuite/gcc.target/mips/gcc-have-sync-compare-and-swap-1.c

## Purpose
Acts as a compile-time/assembly-scan regression test for the MIPS backend, checking compare-and-swap capability reporting.

## Important APIs/Data Structures
The file exposes almost no API surface beyond a tiny function or declaration set; the substantive contract is encoded in the GCC testsuite directives and the backend output they demand.

## Control Flow
Control flow is intentionally minimal and mostly straight-line; the value of the file comes from the target options and the resulting emitted code rather than from complex source logic.

## Dependencies
Harness dependencies: DejaGnu execution/compile mode selection, the exact `dg-options` backend configuration.

## Integration Points
The file integrates with the MIPS backend by driving ABI, ISA, CPU, or PIC-specific lowering and checking the resulting code or runtime behavior.

## Risks
The dominant risk is backend-output drift: these tests are intentionally tiny, so equivalent code-generation changes can require expectation updates.

## Test/Build Signals
Execution mode: `dg-do preprocess`. Option surface: `dg-options "isa>=2 -mgp32"`.
