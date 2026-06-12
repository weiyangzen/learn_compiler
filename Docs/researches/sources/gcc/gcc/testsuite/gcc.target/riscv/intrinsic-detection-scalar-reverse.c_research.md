# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/intrinsic-detection-scalar-reverse.c

## Purpose
This preprocess-only test validates the intrinsic-detection macro contract exported by the RISC-V intrinsic headers. It distinguishes ordinary ISA feature macros from `__riscv_intrinsic_*` detection macros and fails immediately if the header surfaces the wrong names or values.

## Important APIs/Data Structures
The file exposes a very small code surface. headers: `riscv_crypto.h`, `riscv_bitmanip.h`.

## Control Flow
Preprocessor conditionals run first and act as hard gates: any unexpected macro configuration turns into an immediate compile/preprocess failure via `#error`.

## Dependencies
This file depends on the GCC testsuite harness and on target-specific command-line settings embedded in the source. mode: dg-do: preprocess options: dg-options: -march=rv64gc -mabi=lp64d headers: `riscv_crypto.h`, `riscv_bitmanip.h`.

## Integration Points
The integration point is the public intrinsic header layer (`riscv_crypto.h`, `riscv_bitmanip.h`) rather than generated machine code.

## Risks
The file hard-codes header macro names and exact value `1`, so any API renaming, composite-macro policy change, or include-order regression will trip it immediately.

## Test/Build Signals
Execution mode: dg-do: preprocess. Key build options: dg-options: -march=rv64gc -mabi=lp64d.
