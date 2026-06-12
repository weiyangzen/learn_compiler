# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/clz_u32.c

## Purpose
Checks count-leading-zero intrinsics for the signed or unsigned lane width in the filename across merge, zeroing, and passthrough predicate styles.

## Important APIs/Data Structures
- Source include surface: `test_sve_acle.h`
- SVE/scalar types exercised: `svuint32_t`
- Test harness macros: `TEST_UNIFORM_Z` (uniform vector-result harness)
- ACLE entry points under test: `svuint32_t`, `svclz_u32_m`, `svclz_m`, `svclz_u32_z`, `svclz_z`, `svclz_u32_x`, `svclz_x`
- Assembly forms expected in comments: `clz`, `mov`, `movprfx`

## Control Flow
- There is no normal runtime control flow. The file is a flat list of macro-expanded functions, each representing one lowering scenario.
- The scenarios are named to distinguish tieing, untied destinations, predicate mode, operand source, and constant/lane choice: `clz_u32_m_tied12`, `clz_u32_m_tied1`, `clz_u32_m_tied2`, `clz_u32_m_untied`, `clz_u32_z_tied1`, `clz_u32_z_untied`, `clz_u32_x_tied1`, `clz_u32_x_untied`
- When the test runs, GCC compiles the file with `-DCHECK_ASM`, emits assembly for each generated function, and the DejaGnu `check-function-bodies` hook matches that output against the adjacent regex comments.
- The expected sequences also pin down helper instructions around the main opcode: `mov`, `movprfx`.

## Dependencies
- Header include: `test_sve_acle.h`
- DejaGnu directive: `{ dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } }`

## Integration Points
- This file plugs into GCC's AArch64 SVE ACLE assembly testsuite; the generated functions are compile-only probes rather than runtime tests.
- Each macro invocation pairs a type-specific intrinsic with its overloaded alias to verify both front-end name resolution and backend lowering.
- The comment blocks above each generated function act as regex contracts consumed by `check-function-bodies` during the DejaGnu run.

## Risks
- Unary operations like `clz` expose destination initialization clearly, making the test sensitive to tieing strategy and `movprfx` insertion.
- Signed and unsigned files use the same core instruction, so most value here is in API surface coverage rather than distinct backend opcodes.

## Test/Build Signals
- Generated checks (8): `clz_u32_m_tied12`, `clz_u32_m_tied1`, `clz_u32_m_tied2`, `clz_u32_m_untied`, `clz_u32_z_tied1`, `clz_u32_z_untied`, `clz_u32_x_tied1`, `clz_u32_x_untied`
- Harness macros used: `TEST_UNIFORM_Z` (uniform vector-result harness)
- Intrinsics referenced: `svuint32_t`, `svclz_u32_m`, `svclz_m`, `svclz_u32_z`, `svclz_z`, `svclz_u32_x`, `svclz_x`
- Types referenced: `svuint32_t`
- Expected assembly mnemonics: `clz`, `mov`, `movprfx`
- Signal type: compile-only assembly pattern check; there is no runtime execution path in this file.
