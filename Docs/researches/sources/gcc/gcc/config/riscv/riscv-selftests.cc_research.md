# Research: sources/gcc/gcc/config/riscv/riscv-selftests.cc

## Purpose
This file contains target-specific selftests for the RISC-V backend. The tests focus on scalable vector/poly-int calculations, constant vector construction, broadcast formation, and vectorize-related mode selection.

## Important APIs/Data Structures
- `class riscv_selftest_arch_abi_setter`: RAII helper that temporarily switches active architecture/ABI state for a test and restores it afterward.
- Test helpers:
  - `simple_poly_selftest`
  - `run_poly_int_selftest`
  - `run_const_vector_selftests`
  - `run_broadcast_selftests`
  - `test_vectorize_related_mode`
  - `run_vectorize_related_mode_*`
- Public entry point:
  - `selftest::riscv_run_selftests()`

## Control Flow
The file groups selftests by topic. Poly-int tests instantiate different architecture/ABI combinations and assert that scalable mode formulas produce expected values. Constant-vector tests inspect emitted RTL forms to make sure splats and all-ones constants use the expected canonical representations. Broadcast tests verify source shapes for memory and register broadcasts. Vectorize-related mode tests exercise both VLA and VLS mode derivation across RV64GCV and RV32+Zve32x configurations. The final entry point conditionally skips poly-int tests on `rv32` hosts, then runs the remaining suites.

## Dependencies
The file depends on GCC selftest infrastructure, target mode and RTL helpers, and the option enums from `riscv-opts.h`. It also depends on vector mode logic declared in `riscv-protos.h`.

## Integration Points
- Provides the main target selftest entry point advertised in `riscv-protos.h`.
- Exercises mode and vector helper behavior defined by the target option and mode layers.

## Risks
The tests are sensitive to canonical RTL form, not just semantic correctness. Legitimate implementation changes can therefore require test updates. The host-width skip for some poly-int tests also means not every configuration is validated on every build host.

## Test/Build Signals
This file is itself the strongest test signal in the listed subset. Failures here directly indicate regressions in scalable-vector arithmetic, constant construction, broadcast lowering, or mode relationship logic.
