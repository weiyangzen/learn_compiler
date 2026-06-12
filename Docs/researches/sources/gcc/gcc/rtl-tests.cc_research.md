# Research: sources/gcc/gcc/rtl-tests.cc

## Purpose
This file is the selftest entry point for core RTL handling. It exercises printing, compact dumping, reuse-ID emission, instruction classification-related helpers, unconditional jump construction, polymorphic integer RTL constants, and repeated-vector dumping. It is guarded by `#if CHECKING_P`, so it is part of GCC's checking/selftest regime rather than production code generation.

## Important APIs and data structures
- `verify_print_pattern` checks `print_pattern` output.
- `assert_rtl_dump_eq` writes RTL to a temp file via `rtx_writer`, reads it back, and compares the textual dump against an expected string.
- Test cases:
  - `test_dumping_regs`
  - `test_dumping_insns`
  - `test_dumping_rtx_reuse`
  - `test_single_set`
  - `test_uncond_jump`
  - `const_poly_int_tests<N>::run`
  - `test_dumping_repeat`
- `rtl_tests_cc_tests` is the file-level test runner invoked by the selftest framework.
- Important RTL structures exercised include `rtx`, `rtx_insn`, `rtvec`, `rtx_reuse_manager`, label refs, jump patterns, and `poly_int`-backed constants.

## Control flow
- The file follows a standard selftest pattern: helper assertions, then independent `static` test functions, then one public runner.
- `assert_rtl_dump_eq` uses file I/O rather than an in-memory stream, which means dump verification depends on the same serialization path used by real RTL printing code.
- `test_dumping_regs` conditionally runs some expectations only when `Pmode == DImode`, acknowledging target dependence of virtual-register dumps.
- `test_dumping_rtx_reuse` manually preprocesses repeated nodes through `rtx_reuse_manager`, verifies assigned IDs, and then checks first-use versus reuse-only dump formatting.
- `test_uncond_jump` constructs a `SET (pc) (label_ref ...)`, validates both structural RTL properties and higher-level jump predicates such as `any_uncondjump_p`, `simplejump_p`, and `control_flow_insn_p`.
- `const_poly_int_tests<N>::run` checks uniqueness, conversion helpers, and `plus_constant` folding across symbolic, `CONST`, and integer forms.
- `rtl_tests_cc_tests` runs all tests and then purges global instruction-chain state with `set_first_insn(NULL)` and `set_last_insn(NULL)` to avoid leakage into other tests.

## Dependencies
- Pulls in a broad slice of frontend-independent GCC infrastructure: core RTL, pretty-printing, CFG/build helpers, the selftest framework, function state, memory model helpers, and RTL emission APIs.
- Depends on assertion macros such as `ASSERT_STREQ`, `ASSERT_RTL_DUMP_EQ`, `ASSERT_EQ`, `ASSERT_TRUE`, and related selftest utilities defined elsewhere.

## Integration points
- Validates behavior implemented in `rtl.cc` and related dumping/printing modules. For this subset, it is the clearest test/build signal for the generic RTL utilities.
- Because the tests create and emit real RTL objects, they also serve as regression coverage for constructors/macros generated from `rtl.def`.
- The runner function is meant to be registered into GCC's selftest harness, not executed ad hoc.

## Risks
- The tests are selective rather than exhaustive. They validate representative behavior for dumping and constant handling, but they do not cover many edge cases in `copy_rtx`, `rtx_equal_p`, or the full RTL code universe from `rtl.def`.
- Some expectations are target-sensitive and therefore intentionally conditional. That keeps tests portable but leaves target-specific formatting to other selftests.
- The tests mutate global RTL instruction-chain state and rely on explicit cleanup at the end. Additional early returns or failures could leave residue for later tests.

## Test/build signals
- This file is itself the primary test signal in the provided subset.
- It covers printing, dump stability, jump predicates, `single_set`, constant folding helpers, and repeated-vector formatting.
- Successful checking builds with selftests enabled indicate that the corresponding core RTL helpers still serialize and classify objects in the expected textual form.
