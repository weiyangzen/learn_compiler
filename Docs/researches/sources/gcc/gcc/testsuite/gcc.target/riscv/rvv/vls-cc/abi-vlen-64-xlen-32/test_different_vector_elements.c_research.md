# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/vls-cc/abi-vlen-64-xlen-32/test_different_vector_elements.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `test_different_vector_elements.c` under `sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/vls-cc/abi-vlen-64-xlen-32`. DejaGNU drives it as a `compile` case, and the embedded directives define the RVV-specific pass condition. It exists to lock down RISC-V VLS calling-convention lowering for `abi-vlen-64-xlen-32` wrappers. The source itself is intentionally thin: it picks one ABI_VLEN target, includes a shared scenario header, and asserts register or return-lowering details in the RTL expand dump. Scenario-shaping compiler options include -march=rv32gc_zve64d_zvl64b -mabi=ilp32d -fdump-rtl-expand.

## Important APIs/data structures
- Local macro definitions shaping the testcase: ABI_VLEN.
- Direct include dependencies that provide the effective API: "../common/test_different_vector_elements.h".

## Control flow
- Control flow is mostly declarative: define `ABI_VLEN`, include one shared scenario header, then let `dg-final` RTL scans validate how GCC mapped arguments and results during expand.
- Final validation is partly delegated to scan directives such as \(set \(reg.*:V16QI \d+ \[ byte_vec \]\)[[:space:]]+\(reg.*:V16QI \d+ v8 \[ byte_vec \]\)\), \(set \(reg.*:V8HI \d+ \[ short_vec \]\)[[:space:]]+\(reg.*:V8HI \d+ v10 \[ short_vec \]\)\), \(set \(reg.*:V4SI \d+ \[ int_vec \]\)[[:space:]]+\(reg.*:V4SI \d+ v12 \[ int_vec \]\)\), \(set \(reg.*:V2DI \d+ \[ long_vec \]\)[[:space:]]+\(reg.*:V2DI \d+ v14 \[ long_vec \]\)\), so DejaGNU performs the last observable check after compilation.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements none.
- In-source compiler-option dependencies: -march=rv32gc_zve64d_zvl64b -mabi=ilp32d -fdump-rtl-expand.
- Conditional skip or expected-failure filters: { *-*-*.
- Source-level include dependencies: "../common/test_different_vector_elements.h".
- Local macro definitions that shape the testcase: ABI_VLEN.
- The test family depends on GCC's `riscv_vls_cc` attribute implementation, fixed-length vector extension semantics, and target triples that match the chosen ABI_VLEN and XLEN combination.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler dumps, assembler fragments, or runtime aborts become the pass/fail interface.
- Its strongest integration point is backend artifact checking, especially \(set \(reg.*:V16QI \d+ \[ byte_vec \]\)[[:space:]]+\(reg.*:V16QI \d+ v8 \[ byte_vec \]\)\), \(set \(reg.*:V8HI \d+ \[ short_vec \]\)[[:space:]]+\(reg.*:V8HI \d+ v10 \[ short_vec \]\)\), \(set \(reg.*:V4SI \d+ \[ int_vec \]\)[[:space:]]+\(reg.*:V4SI \d+ v12 \[ int_vec \]\)\), \(set \(reg.*:V2DI \d+ \[ long_vec \]\)[[:space:]]+\(reg.*:V2DI \d+ v14 \[ long_vec \]\)\), which couples the testcase to RVV instruction selection, calling-convention lowering, or `vsetvl` optimization.
- It also depends on neighboring fixture headers such as "../common/test_different_vector_elements.h", which provide shared macros, data layouts, or scenario bodies.
- These ABI wrappers specifically bridge shared scenario code in `common/` to one concrete `-march` and `-mabi` setting, then compare the generated RTL register moves against the expected argument/return convention.

## Risks
- Artifact scans validate representation more than full semantics; the compiler could still emit \(set \(reg.*:V16QI \d+ \[ byte_vec \]\)[[:space:]]+\(reg.*:V16QI \d+ v8 \[ byte_vec \]\)\), \(set \(reg.*:V8HI \d+ \[ short_vec \]\)[[:space:]]+\(reg.*:V8HI \d+ v10 \[ short_vec \]\)\), \(set \(reg.*:V4SI \d+ \[ int_vec \]\)[[:space:]]+\(reg.*:V4SI \d+ v12 \[ int_vec \]\)\), \(set \(reg.*:V2DI \d+ \[ long_vec \]\)[[:space:]]+\(reg.*:V2DI \d+ v14 \[ long_vec \]\)\) while missing nearby correctness or profitability issues.
- Compile-only coverage is intentionally narrow, so runtime ABI, aliasing, or data-dependent bugs can stay invisible if the emitted pattern still matches.
- RTL expand scans are brittle against benign internal register-numbering or lowering refactors, so maintenance risk is coupled to GCC internals as much as to ABI correctness.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -march=rv32gc_zve64d_zvl64b -mabi=ilp32d -fdump-rtl-expand.
- Final scan directives recorded in comments: /* { dg-final { scan-rtl-dump {\(set \(reg.*:V16QI \d+ \[ byte_vec \]\)[[:space:]]+\(reg.*:V16QI \d+ v8 \[ byte_vec \]\)\)} "expand" } } */, /* { dg-final { scan-rtl-dump {\(set \(reg.*:V8HI \d+ \[ short_vec \]\)[[:space:]]+\(reg.*:V8HI \d+ v10 \[ short_vec \]\)\)} "expand" } } */, /* { dg-final { scan-rtl-dump {\(set \(reg.*:V4SI \d+ \[ int_vec \]\)[[:space:]]+\(reg.*:V4SI \d+ v12 \[ int_vec \]\)\)} "expand" } } */, /* { dg-final { scan-rtl-dump {\(set \(reg.*:V2DI \d+ \[ long_vec \]\)[[:space:]]+\(reg.*:V2DI \d+ v14 \[ long_vec \]\)\)} "expand" } } */.
