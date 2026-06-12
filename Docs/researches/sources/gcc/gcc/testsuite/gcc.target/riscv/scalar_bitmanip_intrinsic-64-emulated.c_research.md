# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/scalar_bitmanip_intrinsic-64-emulated.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `scalar_bitmanip_intrinsic-64-emulated.c` under `sources/gcc/gcc/testsuite/gcc.target/riscv`. DejaGNU drives it as a `compile` case, and the embedded directives define the observable backend contract. It exists to lock down mapping of scalar bitmanip intrinsics onto the exact Zbb, Zbc, Zbkb, Zbkc, and Zbkx instruction mnemonics. The main callable surface is foo, foo2, foo3, foo4. Scenario-shaping options include -march=rv64gc_zbb_zbc_zbkb_zbkc -mabi=lp64d.

## Important APIs/data structures
- Function definitions in the file: foo, foo2, foo3, foo4.
- RISC-V intrinsic entry points used directly: __riscv_rev8_32, __riscv_brev8_32, __riscv_orc_b_32, __riscv_clmul_32.
- Included headers that provide the effective API: "riscv_bitmanip.h".

## Control flow
- The source keeps branching shallow so one backend lowering path dominates the final checks.
- Raw source flow-shaping constructs include 4 `return` site(s).
- Named entry points participating directly are foo, foo2, foo3, foo4.
- Final validation is deferred to directives such as \mrev8, brev8, clmul, orc.b, sext.w, so DejaGNU performs the observable check after compilation.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements rv64.
- In-source compiler-option dependencies: -march=rv64gc_zbb_zbc_zbkb_zbkc -mabi=lp64d.
- Conditional skip or expected-failure filters: dg-skip-if "" *-*-* "-g" "-O0" "-flto".
- Source-level include dependencies: "riscv_bitmanip.h".

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so dumps, assembler fragments, and target-option handling become the pass/fail interface.
- Its strongest integration point is artifact scanning, especially \mrev8, brev8, clmul, orc.b, sext.w, which couples the testcase to exact backend lowering details.
- It also integrates with neighboring fixture headers such as "riscv_bitmanip.h", which provide shared data tables, helper macros, or target-specific wrappers.
- RISC-V intrinsics like __riscv_rev8_32, __riscv_brev8_32, __riscv_orc_b_32, __riscv_clmul_32 bind the source directly to the frontend headers and the backend intrinsic expander.

## Risks
- The main brittleness comes from textual scan directives: harmless instruction scheduling, mnemonic aliases, or dump formatting changes can fail the test without changing semantics.
- Intrinsic mapping tests can break if headers rename wrappers or if the backend legitimately expands one intrinsic into a different but equivalent instruction sequence.
- The testcase is also gated by specific options -march=rv64gc_zbb_zbc_zbkb_zbkc -mabi=lp64d, so target-default or optimization-level changes can alter coverage.

## Test/build signals
- DejaGNU mode is compile, which is the primary build or execution signal for this file.
- Final `dg-final` checks look for \mrev8, brev8, clmul, orc.b, sext.w.
- Effective-target prerequisites are rv64.
- Reproduction depends on the in-file option set -march=rv64gc_zbb_zbc_zbkb_zbkc -mabi=lp64d.
