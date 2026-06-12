# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/matrix_add_const.c

## Purpose
This compile-only RTL test checks that `ext_dce` recognizes and transforms a simple scalar accumulation loop. The source is intentionally plain C so the pass result is attributable to GCC’s optimization pipeline, not target intrinsics.

## Important APIs/Data Structures
The file exposes a very small code surface. functions: `matrix_add_const`.

## Control Flow
The source loop is intentionally simple so the interesting control flow is in optimization: GCC should recognize the loop pattern and report the targeted RTL transformation.

## Dependencies
This file depends on the GCC testsuite harness and on target-specific command-line settings embedded in the source. mode: dg-do: compile { target { ! riscv_abi_e options: dg-options: -O2 -fdump-rtl-ext_dce -march=rv64gc -mabi=lp64d; dg-options: -O2 -fdump-rtl-ext_dce -march=rv32gc backend pass dependency: `ext_dce` RTL dump generation.

## Integration Points
The file integrates with a named RTL optimization pass and uses the dump as the authoritative signal that the intended transformation happened. The final DejaGNU checks are the observable contract: { dg-final { scan-rtl-dump {Successfully transformed} "ext_dce" } }

## Risks
The file uses exact textual scans over assembler, dumps, or macro names, so it is more brittle to backend wording changes than to semantic regressions in generated code.

## Test/Build Signals
Execution mode: dg-do: compile { target { ! riscv_abi_e. Key build options: dg-options: -O2 -fdump-rtl-ext_dce -march=rv64gc -mabi=lp64d; dg-options: -O2 -fdump-rtl-ext_dce -march=rv32gc. Positive checks: scan-rtl-dump {Successfully transformed.
