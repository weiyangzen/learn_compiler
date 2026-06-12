# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/scalar_bitmanip_intrinsic-32.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `scalar_bitmanip_intrinsic-32.c` under `sources/gcc/gcc/testsuite/gcc.target/riscv`. DejaGNU drives it as a `compile` case, and the embedded directives define the observable backend contract. It exists to lock down mapping of scalar bitmanip intrinsics onto the exact Zbb, Zbc, Zbkb, Zbkc, and Zbkx instruction mnemonics. The main callable surface is foo1, foo2, foo3, foo4, foo5, foo6, foo7, foo8, foo9, foo10, foo11, foo12, and 3 more. Scenario-shaping options include -march=rv32gc_zbb_zbc_zbkb_zbkc_zbkx -mabi=ilp32d.

## Important APIs/data structures
- Function definitions in the file: foo1, foo2, foo3, foo4, foo5, foo6, foo7, foo8, foo9, foo10, foo11, foo12, foo13, foo14, foo15.
- RISC-V intrinsic entry points used directly: __riscv_clz_32, __riscv_ctz_32, __riscv_cpop_32, __riscv_orc_b_32, __riscv_ror_32, __riscv_rol_32, __riscv_rev8_32, __riscv_brev8_32, __riscv_zip_32, __riscv_unzip_32, __riscv_clmul_32, __riscv_clmulh_32, __riscv_clmulr_32, __riscv_xperm4_32, __riscv_xperm8_32.
- Included headers that provide the effective API: "riscv_bitmanip.h".

## Control flow
- The source keeps branching shallow so one backend lowering path dominates the final checks.
- Raw source flow-shaping constructs include 15 `return` site(s).
- Named entry points participating directly are foo1, foo2, foo3, foo4, foo5, foo6, foo7, foo8, foo9, foo10, foo11, foo12, foo13, foo14, and 1 more.
- Final validation is deferred to directives such as \mrev8, \mbrev8, \mzip, \munzip, clz, ctz, cpop, orc.b, and 7 more, so DejaGNU performs the observable check after compilation.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements rv32.
- In-source compiler-option dependencies: -march=rv32gc_zbb_zbc_zbkb_zbkc_zbkx -mabi=ilp32d.
- Conditional skip or expected-failure filters: dg-skip-if "" *-*-* "-g" "-flto".
- Source-level include dependencies: "riscv_bitmanip.h".

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so dumps, assembler fragments, and target-option handling become the pass/fail interface.
- Its strongest integration point is artifact scanning, especially \mrev8, \mbrev8, \mzip, \munzip, clz, ctz, cpop, orc.b, and 7 more, which couples the testcase to exact backend lowering details.
- It also integrates with neighboring fixture headers such as "riscv_bitmanip.h", which provide shared data tables, helper macros, or target-specific wrappers.
- RISC-V intrinsics like __riscv_clz_32, __riscv_ctz_32, __riscv_cpop_32, __riscv_orc_b_32, __riscv_ror_32, __riscv_rol_32, __riscv_rev8_32, __riscv_brev8_32, __riscv_zip_32, __riscv_unzip_32, __riscv_clmul_32, __riscv_clmulh_32, and 3 more bind the source directly to the frontend headers and the backend intrinsic expander.

## Risks
- The main brittleness comes from textual scan directives: harmless instruction scheduling, mnemonic aliases, or dump formatting changes can fail the test without changing semantics.
- Intrinsic mapping tests can break if headers rename wrappers or if the backend legitimately expands one intrinsic into a different but equivalent instruction sequence.
- The testcase is also gated by specific options -march=rv32gc_zbb_zbc_zbkb_zbkc_zbkx -mabi=ilp32d, so target-default or optimization-level changes can alter coverage.

## Test/build signals
- DejaGNU mode is compile, which is the primary build or execution signal for this file.
- Final `dg-final` checks look for \mrev8, \mbrev8, \mzip, \munzip, clz, ctz, cpop, orc.b, ror, rol, and 5 more.
- Effective-target prerequisites are rv32.
- Reproduction depends on the in-file option set -march=rv32gc_zbb_zbc_zbkb_zbkc_zbkx -mabi=ilp32d.
