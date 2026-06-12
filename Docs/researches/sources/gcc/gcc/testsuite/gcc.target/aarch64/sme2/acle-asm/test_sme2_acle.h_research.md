# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme2/acle-asm/test_sme2_acle.h

## Purpose
Provides reusable SME2 ACLE test scaffolding macros. It binds fixed general-purpose and vector register names, synthesizes tiny wrapper bodies with `PROTO`/`INVOKE`, and gives the C test files a stable way to force GCC to emit predictable ZA and ZT0 instruction sequences for assembly matching.

## Important APIs/Data Structures
- Vector and scalar types exercised here: `fpm_t`.
- Primary harness macros: `TEST_ZA_X1`, `TEST_ZA_XN`, `TEST_READ_ZA_XN`, `TEST_ZA_SINGLE`, `TEST_ZA_SINGLE_Z15`, `TEST_ZA_LANE`, and 1 more.
- Direct wrapper entry points declared with `PROTO`: `NAME`.
- Key ACLE calls and helper symbols: `fpm_t`.

## Control Flow
- Each macro allocates named scalar and Z registers with GNU `register ... __asm(...)` declarations, issues an empty inline asm block to materialize those bindings, and then delegates to `INVOKE(CODE1, CODE2)` so the including C file can compare overloaded and explicit intrinsic spellings.
- There is no runtime branching in the header; control flow is entirely at macro-expansion time, which makes the including tests deterministic and easy for `check-function-bodies` to match.

## Dependencies
- Source includes: `../../sme/acle-asm/test_sme_acle.h`.
- Per-file target requirements are inherited from the surrounding AArch64 SME2 testsuite configuration and from the shared header rather than from local `#pragma GCC target` lines.
- The file depends on GCC understanding Arm SME2 ACLE types and intrinsics named in the source comments and call sites; without that front-end support the wrappers would not compile into the intended bodies.

## Integration Points
- Includes `../../sme/acle-asm/test_sme_acle.h`, which supplies the macro harness and keeps the file plugged into the existing AArch64 SME/SME2 ACLE asm test layout.
- Uses macro wrappers such as `TEST_ZA_X1`, `TEST_ZA_XN`, `TEST_READ_ZA_XN`, `TEST_ZA_SINGLE`, `TEST_ZA_SINGLE_Z15`, `TEST_ZA_LANE`, and 1 more so this file participates in the shared register-allocation discipline established by the local SME2 test harness.
- Calls ACLE entry points including `fpm_t`, linking the front-end intrinsic names to backend SME2 instruction selection.

## Risks
- Several wrappers reserve or spill `z15`, so the expected sequence depends on GCC preserving a fixed architectural register around the tested intrinsic.
- Files that program `fpmr` rely on correct floating-point mode state handling; a backend change could still satisfy the mnemonic regex while mismanaging mode semantics around the call.
- Because the file is a compile-only assembly regression test, it does not execute the intrinsic at runtime and therefore cannot expose data-dependent behavioral errors on hardware.

## Test/Build Signals
- Build gating: the file is assembled under the default AArch64 testsuite flow and finishes with a body-pattern check rather than a runtime execution step.
