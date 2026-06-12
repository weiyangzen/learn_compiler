# Research: sources/gcc/gcc/testsuite/gcc.target/msp430/msp_abi_div_funcs.c

## Purpose
This MSP430 testsuite file targets MSP ABI helper selection. Its harness is anchored by `main`.

## Important APIs/Data Structures
Defined functions: `main`. Important types or tagged objects: `uint32`, `uint64`. Macros/constants steering the scenario include `DEBUG`. Builtin or runtime touchpoints: `__mspabi_divul`, `__mspabi_divlu`, `__mspabi_divull`, `__mspabi_divllu`. Attributes explicitly exercised include `noreturn`, `noinline`.

## Control Flow
`main` performs narrow validation and aborts immediately when code generation or runtime behavior diverges.

## Dependencies
Option-sensitive behavior is driven by `{ dg-options "-std=c99" }`. MSP ABI helper entry points are expected from libgcc/runtime support rather than this source file.

## Integration Points
The file plugs directly into the MSP430 backend path for MSP ABI helper selection.

## Risks
The test is narrow by design and may not detect regressions outside the specific backend decision point it exercises.

## Test/Build Signals
Mode: { dg-do run }. Options: { dg-options "-std=c99" }.
