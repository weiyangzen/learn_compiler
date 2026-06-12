# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/vls-cc/test_256_abi_vlen_very_large_vector.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `test_256_abi_vlen_very_large_vector.c` under `sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/vls-cc`. DejaGNU drives it as a `compile` case, and the embedded directives define the RVV-specific pass condition. It exists to lock down fixed-length vector argument and return packing against explicit `riscv_vls_cc` ABI_VLEN settings. Scenario-shaping compiler options include -march=rv32gcv_zvl512b -mabi=ilp32d -fdump-rtl-expand.

## Important APIs/data structures
- Direct include dependencies that provide the effective API: "vls-cc-common.h".
- GCC attributes participating in semantics or optimization: riscv_vls_cc.

## Control flow
- The file keeps control flow shallow so one vectorizer or backend transformation dominates the observable result.
- Raw source flow-shaping constructs include 1 `return` site(s).
- Final validation is partly delegated to scan directives such as \(set \(reg.*:V16SI \d+ \[ vec \]\)[[:space:]]+\(reg.*:V16SI \d+ v8 \[ vec \]\)\), \(set \(reg.*:V16SI \d+ v8\)[[:space:]]+\(reg.*:V16SI \d+ \[ <retval>.*\]\)\), so DejaGNU performs the last observable check after compilation.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements none.
- In-source compiler-option dependencies: -march=rv32gcv_zvl512b -mabi=ilp32d -fdump-rtl-expand.
- Conditional skip or expected-failure filters: { *-*-*.
- Source-level include dependencies: "vls-cc-common.h".
- Attribute parsing or optimization decisions depend on GCC honoring: riscv_vls_cc.
- The test family depends on GCC's `riscv_vls_cc` attribute implementation, fixed-length vector extension semantics, and target triples that match the chosen ABI_VLEN and XLEN combination.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler dumps, assembler fragments, or runtime aborts become the pass/fail interface.
- Its strongest integration point is backend artifact checking, especially \(set \(reg.*:V16SI \d+ \[ vec \]\)[[:space:]]+\(reg.*:V16SI \d+ v8 \[ vec \]\)\), \(set \(reg.*:V16SI \d+ v8\)[[:space:]]+\(reg.*:V16SI \d+ \[ <retval>.*\]\)\), which couples the testcase to RVV instruction selection, calling-convention lowering, or `vsetvl` optimization.
- It also depends on neighboring fixture headers such as "vls-cc-common.h", which provide shared macros, data layouts, or scenario bodies.
- Attribute handling is part of the contract through riscv_vls_cc.

## Risks
- Artifact scans validate representation more than full semantics; the compiler could still emit \(set \(reg.*:V16SI \d+ \[ vec \]\)[[:space:]]+\(reg.*:V16SI \d+ v8 \[ vec \]\)\), \(set \(reg.*:V16SI \d+ v8\)[[:space:]]+\(reg.*:V16SI \d+ \[ <retval>.*\]\)\) while missing nearby correctness or profitability issues.
- Compile-only coverage is intentionally narrow, so runtime ABI, aliasing, or data-dependent bugs can stay invisible if the emitted pattern still matches.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -march=rv32gcv_zvl512b -mabi=ilp32d -fdump-rtl-expand.
- Final scan directives recorded in comments: /* { dg-final { scan-rtl-dump {\(set \(reg.*:V16SI \d+ \[ vec \]\)[[:space:]]+\(reg.*:V16SI \d+ v8 \[ vec \]\)\)} "expand" } } */, /* { dg-final { scan-rtl-dump {\(set \(reg.*:V16SI \d+ v8\)[[:space:]]+\(reg.*:V16SI \d+ \[ <retval>.*\]\)\)} "expand" } } */.
