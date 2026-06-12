# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/scalar_crypto_intrinsic-32.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `scalar_crypto_intrinsic-32.c` under `sources/gcc/gcc/testsuite/gcc.target/riscv`. DejaGNU drives it as a `compile` case, and the embedded directives define the observable backend contract. It exists to lock down mapping of scalar crypto intrinsics onto the exact Zk* instruction mnemonics. The main callable surface is foo1, foo2, foo3, foo4, foo5, foo6, foo7, foo8, foo9, foo10, foo11, foo12, and 6 more. Scenario-shaping options include -march=rv32gc_zknd_zkne_zknh_zksed_zksh -mabi=ilp32d.

## Important APIs/data structures
- Function definitions in the file: foo1, foo2, foo3, foo4, foo5, foo6, foo7, foo8, foo9, foo10, foo11, foo12, foo13, foo14, foo15, foo16, and 2 more.
- RISC-V intrinsic entry points used directly: __riscv_aes32dsi, __riscv_aes32dsmi, __riscv_aes32esi, __riscv_aes32esmi, __riscv_sha256sig0, __riscv_sha256sig1, __riscv_sha256sum0, __riscv_sha256sum1, __riscv_sha512sig0h, __riscv_sha512sig0l, __riscv_sha512sig1h, __riscv_sha512sig1l, __riscv_sha512sum0r, __riscv_sha512sum1r, __riscv_sm3p0, __riscv_sm3p1, and 2 more.
- Included headers that provide the effective API: "riscv_crypto.h".

## Control flow
- The source keeps branching shallow so one backend lowering path dominates the final checks.
- Raw source flow-shaping constructs include 18 `return` site(s).
- Named entry points participating directly are foo1, foo2, foo3, foo4, foo5, foo6, foo7, foo8, foo9, foo10, foo11, foo12, foo13, foo14, and 4 more.
- Final validation is deferred to directives such as aes32dsi, aes32dsmi, aes32esi, aes32esmi, sha256sig0, sha256sig1, sha256sum0, sha256sum1, and 10 more, so DejaGNU performs the observable check after compilation.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements rv32.
- In-source compiler-option dependencies: -march=rv32gc_zknd_zkne_zknh_zksed_zksh -mabi=ilp32d.
- Conditional skip or expected-failure filters: dg-skip-if "" *-*-* "-g" "-flto".
- Source-level include dependencies: "riscv_crypto.h".

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so dumps, assembler fragments, and target-option handling become the pass/fail interface.
- Its strongest integration point is artifact scanning, especially aes32dsi, aes32dsmi, aes32esi, aes32esmi, sha256sig0, sha256sig1, sha256sum0, sha256sum1, and 10 more, which couples the testcase to exact backend lowering details.
- It also integrates with neighboring fixture headers such as "riscv_crypto.h", which provide shared data tables, helper macros, or target-specific wrappers.
- RISC-V intrinsics like __riscv_aes32dsi, __riscv_aes32dsmi, __riscv_aes32esi, __riscv_aes32esmi, __riscv_sha256sig0, __riscv_sha256sig1, __riscv_sha256sum0, __riscv_sha256sum1, __riscv_sha512sig0h, __riscv_sha512sig0l, __riscv_sha512sig1h, __riscv_sha512sig1l, and 6 more bind the source directly to the frontend headers and the backend intrinsic expander.

## Risks
- The main brittleness comes from textual scan directives: harmless instruction scheduling, mnemonic aliases, or dump formatting changes can fail the test without changing semantics.
- Intrinsic mapping tests can break if headers rename wrappers or if the backend legitimately expands one intrinsic into a different but equivalent instruction sequence.
- The testcase is also gated by specific options -march=rv32gc_zknd_zkne_zknh_zksed_zksh -mabi=ilp32d, so target-default or optimization-level changes can alter coverage.

## Test/build signals
- DejaGNU mode is compile, which is the primary build or execution signal for this file.
- Final `dg-final` checks look for aes32dsi, aes32dsmi, aes32esi, aes32esmi, sha256sig0, sha256sig1, sha256sum0, sha256sum1, sha512sig0h, sha512sig0l, and 8 more.
- Effective-target prerequisites are rv32.
- Reproduction depends on the in-file option set -march=rv32gc_zknd_zkne_zknh_zksed_zksh -mabi=ilp32d.
