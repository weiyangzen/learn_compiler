# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/symbol-range.c

## Purpose
This file is an AArch64 backend test for `symbol-range` in the GCC testsuite. It captures a specific code-generation, ABI, or runtime contract that the AArch64 port must continue to satisfy.

## Important APIs/Data Structures
Visible vector/scalar types: `fixed_regs` Locally defined entry points/helpers: `main` Notable file-scope objects: `fixed_regs`

## Control Flow
The test drives compilation through to link time because symbol placement or relocation behavior is part of the contract being checked. The body itself stays minimal so the linker-visible object layout dominates the outcome. Named functions involved in that flow include `main`.

## Dependencies
The test depends on the GCC DejaGnu testsuite harness for `dg-do`, option injection, and final assembly or runtime checks. Execution or validation is also conditioned on effective-target predicates so the case only runs where the required ISA, TLS model, code model, or hardware feature is available.

## Integration Points
Its main integration point with the backend is the final assembler scan, which checks whether pattern recognition, instruction selection, and sometimes CFI emission matched the expected backend contract.

## Risks
The largest maintenance risk is over-specifying exact assembly syntax or instruction counts; harmless scheduling, register allocation, or spelling changes can break the test without indicating a real semantic regression. This case is tied to backend option parsing, relocation models, or target attributes, so platform-specific defaults can invalidate assumptions if toolchain configuration changes.

## Test/Build Signals
Harness directives: `dg-do link { target two_plus_gigs }`; `dg-do compile { target { ! two_plus_gigs } }`; `dg-options "-O3 -save-temps -mcmodel=small"`; `dg-final { scan-assembler-not "adrp\tx\[0-9\]+, fixed_regs\\\+" }`. Code-level signal comes from the presence of `main`, which is where the backend pattern or runtime expectation is exercised.
