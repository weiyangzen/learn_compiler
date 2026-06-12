# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/vls-cc/abi-vlen-64-xlen-32/test_register_exhaustion_mixed.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `test_register_exhaustion_mixed.c` under `sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/vls-cc/abi-vlen-64-xlen-32`. DejaGNU drives it as a `compile` case, and the embedded directives define the RVV-specific pass condition. It exists to lock down RISC-V VLS calling-convention register exhaustion for `abi-vlen-64-xlen-32`. The source itself is intentionally thin: it picks one ABI_VLEN target, includes a shared scenario header, and asserts register or return-lowering details in the RTL expand dump. Scenario-shaping compiler options include -march=rv32gc_zve64d_zvl64b -mabi=ilp32d -fdump-rtl-expand.

## Important APIs/data structures
- Local macro definitions shaping the testcase: ABI_VLEN.
- Direct include dependencies that provide the effective API: "../common/test_register_exhaustion_mixed.h".

## Control flow
- Control flow is mostly declarative: define `ABI_VLEN`, include one shared scenario header, then let `dg-final` RTL scans validate how GCC mapped arguments and results during expand.
- Final validation is partly delegated to scan directives such as \(set \(reg.*:V4SI \d+ \[ v1 \]\)[[:space:]]+\(reg.*:V4SI \d+ v8 \[ v1 \]\)\), \(set \(reg.*:V4SI \d+ \[ v2 \]\)[[:space:]]+\(reg.*:V4SI \d+ v10 \[ v2 \]\)\), \(set \(reg.*:V4SI \d+ \[ v3 \]\)[[:space:]]+\(reg.*:V4SI \d+ v12 \[ v3 \]\)\), \(set \(reg.*:V4SI \d+ \[ v4 \]\)[[:space:]]+\(reg.*:V4SI \d+ v14 \[ v4 \]\)\), \(set \(reg.*:V4SI \d+ \[ v5 \]\)[[:space:]]+\(reg.*:V4SI \d+ v16 \[ v5 \]\)\), \(set \(reg.*:V4SI \d+ \[ v6 \]\)[[:space:]]+\(reg.*:V4SI \d+ v18 \[ v6 \]\)\), and 2 more, so DejaGNU performs the last observable check after compilation.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements none.
- In-source compiler-option dependencies: -march=rv32gc_zve64d_zvl64b -mabi=ilp32d -fdump-rtl-expand.
- Conditional skip or expected-failure filters: { *-*-*.
- Source-level include dependencies: "../common/test_register_exhaustion_mixed.h".
- Local macro definitions that shape the testcase: ABI_VLEN.
- The test family depends on GCC's `riscv_vls_cc` attribute implementation, fixed-length vector extension semantics, and target triples that match the chosen ABI_VLEN and XLEN combination.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler dumps, assembler fragments, or runtime aborts become the pass/fail interface.
- Its strongest integration point is backend artifact checking, especially \(set \(reg.*:V4SI \d+ \[ v1 \]\)[[:space:]]+\(reg.*:V4SI \d+ v8 \[ v1 \]\)\), \(set \(reg.*:V4SI \d+ \[ v2 \]\)[[:space:]]+\(reg.*:V4SI \d+ v10 \[ v2 \]\)\), \(set \(reg.*:V4SI \d+ \[ v3 \]\)[[:space:]]+\(reg.*:V4SI \d+ v12 \[ v3 \]\)\), \(set \(reg.*:V4SI \d+ \[ v4 \]\)[[:space:]]+\(reg.*:V4SI \d+ v14 \[ v4 \]\)\), \(set \(reg.*:V4SI \d+ \[ v5 \]\)[[:space:]]+\(reg.*:V4SI \d+ v16 \[ v5 \]\)\), \(set \(reg.*:V4SI \d+ \[ v6 \]\)[[:space:]]+\(reg.*:V4SI \d+ v18 \[ v6 \]\)\), \(set \(reg.*:V4SI \d+ \[ v7 \]\)[[:space:]]+\(reg.*:V4SI \d+ v20 \[ v7 \]\)\), \(set \(reg.*:V4SI \d+ \[ v8 \]\)[[:space:]]+\(reg.*:V4SI \d+ v22 \[ v8 \]\)\), which couples the testcase to RVV instruction selection, calling-convention lowering, or `vsetvl` optimization.
- It also depends on neighboring fixture headers such as "../common/test_register_exhaustion_mixed.h", which provide shared macros, data layouts, or scenario bodies.
- These ABI wrappers specifically bridge shared scenario code in `common/` to one concrete `-march` and `-mabi` setting, then compare the generated RTL register moves against the expected argument/return convention.

## Risks
- Artifact scans validate representation more than full semantics; the compiler could still emit \(set \(reg.*:V4SI \d+ \[ v1 \]\)[[:space:]]+\(reg.*:V4SI \d+ v8 \[ v1 \]\)\), \(set \(reg.*:V4SI \d+ \[ v2 \]\)[[:space:]]+\(reg.*:V4SI \d+ v10 \[ v2 \]\)\), \(set \(reg.*:V4SI \d+ \[ v3 \]\)[[:space:]]+\(reg.*:V4SI \d+ v12 \[ v3 \]\)\), \(set \(reg.*:V4SI \d+ \[ v4 \]\)[[:space:]]+\(reg.*:V4SI \d+ v14 \[ v4 \]\)\), and 4 more while missing nearby correctness or profitability issues.
- Compile-only coverage is intentionally narrow, so runtime ABI, aliasing, or data-dependent bugs can stay invisible if the emitted pattern still matches.
- RTL expand scans are brittle against benign internal register-numbering or lowering refactors, so maintenance risk is coupled to GCC internals as much as to ABI correctness.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -march=rv32gc_zve64d_zvl64b -mabi=ilp32d -fdump-rtl-expand.
- Final scan directives recorded in comments: /* { dg-final { scan-rtl-dump {\(set \(reg.*:V4SI \d+ \[ v1 \]\)[[:space:]]+\(reg.*:V4SI \d+ v8 \[ v1 \]\)\)} "expand" } } */, /* { dg-final { scan-rtl-dump {\(set \(reg.*:V4SI \d+ \[ v2 \]\)[[:space:]]+\(reg.*:V4SI \d+ v10 \[ v2 \]\)\)} "expand" } } */, /* { dg-final { scan-rtl-dump {\(set \(reg.*:V4SI \d+ \[ v3 \]\)[[:space:]]+\(reg.*:V4SI \d+ v12 \[ v3 \]\)\)} "expand" } } */, /* { dg-final { scan-rtl-dump {\(set \(reg.*:V4SI \d+ \[ v4 \]\)[[:space:]]+\(reg.*:V4SI \d+ v14 \[ v4 \]\)\)} "expand" } } */, /* { dg-final { scan-rtl-dump {\(set \(reg.*:V4SI \d+ \[ v5 \]\)[[:space:]]+\(reg.*:V4SI \d+ v16 \[ v5 \]\)\)} "expand" } } */, /* { dg-final { scan-rtl-dump {\(set \(reg.*:V4SI \d+ \[ v6 \]\)[[:space:]]+\(reg.*:V4SI \d+ v18 \[ v6 \]\)\)} "expand" } } */, and 2 more.
