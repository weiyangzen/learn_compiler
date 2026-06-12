# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/cls_s64.c

## Purpose
Checks count-leading-sign-bit intrinsics for the signed lane width in the filename across merge, zeroing, and passthrough predicate styles.

## Important APIs/Data Structures
- Source include surface: `test_sve_acle.h`
- SVE/scalar types exercised: `svuint64_t`, `svint64_t`
- Test harness macros: `TEST_DUAL_Z` (dual-vector operand harness)
- ACLE entry points under test: `svuint64_t`, `svint64_t`, `svcls_s64_m`, `svcls_m`, `svcls_s64_z`, `svcls_z`, `svcls_s64_x`, `svcls_x`
- Assembly forms expected in comments: `cls`, `movprfx`

## Control Flow
- There is no normal runtime control flow. The file is a flat list of macro-expanded functions, each representing one lowering scenario.
- The scenarios are named to distinguish tieing, untied destinations, predicate mode, operand source, and constant/lane choice: `cls_s64_m_tied1`, `cls_s64_m_untied`, `cls_s64_z`, `cls_s64_x`
- When the test runs, GCC compiles the file with `-DCHECK_ASM`, emits assembly for each generated function, and the DejaGnu `check-function-bodies` hook matches that output against the adjacent regex comments.
- The expected sequences also pin down helper instructions around the main opcode: `movprfx`.

## Dependencies
- Header include: `test_sve_acle.h`
- DejaGnu directive: `{ dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } }`

## Integration Points
- This file plugs into GCC's AArch64 SVE ACLE assembly testsuite; the generated functions are compile-only probes rather than runtime tests.
- Each macro invocation pairs a type-specific intrinsic with its overloaded alias to verify both front-end name resolution and backend lowering.
- The comment blocks above each generated function act as regex contracts consumed by `check-function-bodies` during the DejaGnu run.

## Risks
- The result type is unsigned even though the input is signed, so API typing and overload resolution are part of what this file implicitly validates.
- The file is sensitive to `movprfx` decisions because the instruction itself is unary and any destination setup shows up in the regex.

## Test/Build Signals
- Generated checks (4): `cls_s64_m_tied1`, `cls_s64_m_untied`, `cls_s64_z`, `cls_s64_x`
- Harness macros used: `TEST_DUAL_Z` (dual-vector operand harness)
- Intrinsics referenced: `svuint64_t`, `svint64_t`, `svcls_s64_m`, `svcls_m`, `svcls_s64_z`, `svcls_z`, `svcls_s64_x`, `svcls_x`
- Types referenced: `svuint64_t`, `svint64_t`
- Expected assembly mnemonics: `cls`, `movprfx`
- Signal type: compile-only assembly pattern check; there is no runtime execution path in this file.
