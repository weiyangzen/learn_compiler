# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/eor_u64.c

## Purpose
- sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/eor_u64.c is a GCC AArch64 SVE ACLE assembly test for the eor_u64 intrinsic family.
- The file covers 37 XOR forms across tied and untied operands, immediate-vs-register RHS shapes where present, and the ACLE policy variants encoded by the function names.
- Its role is not runtime validation; it verifies compiler code generation by pairing ACLE calls with regex-style assembly expectations embedded in block comments and enforced by DejaGnu directives.

## Important APIs/Data Structures
- Primary ACLE entry points used here: `sveor_u64_m`, `sveor_m`, `sveor_n_u64_m`, `sveor_u64_z`, `sveor_z`, `sveor_n_u64_z`, `sveor_u64_x`, `sveor_x`, `sveor_n_u64_x`.
- Vector and tuple types visible in the file: `svuint64_t`.
- Scalar or NEON-side types referenced directly: `uint64_t`.
- Macro harnesses drive function emission rather than hand-written functions; this file uses `TEST_UNIFORM_Z`, `TEST_UNIFORM_ZX`.
- Assembly mnemonics explicitly named by the expectations: `eor`, `ret`, `mov`, `movprfx`.

## Control Flow
- Each test block starts with an assembly comment naming the synthesized function and the instruction sequence that `check-function-bodies` must match.
- A macro invocation then supplies the typed return shape and one or two ACLE spellings, typically the suffixed intrinsic and the overloaded form, so both lower through the same backend path.
- The interesting branch point is register allocation and predicate policy selection, visible through tied vs untied destinations, `movprfx` setup for merge/zeroing forms, and scalar duplication for `_n_` variants.

## Dependencies
- Direct source dependency: #include "test_sve_acle.h", which supplies the macro harness and declarations needed for the ACLE tests.
- Test harness directives in this file: `/* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */`.
- The file depends on GCC being configured with AArch64 SVE ACLE support and on the DejaGnu `check-function-bodies` mechanism that compares emitted assembly against the comment regexes.

## Integration Points
- Integration is through the GCC testsuite path itself: the file is one node in the `gcc.target/aarch64/sve/acle/asm` corpus and is meant to be run alongside sibling intrinsic-lowering tests.
- Within the compiler pipeline, it touches the ACLE front-end builtin mapping, overload resolution where the overloaded form is present, register allocation decisions around tied operands, and final AArch64 assembly printing.

## Risks
- The tests are assembly-pattern based, so legitimate backend rewrites can fail the file even when semantics stay correct; the comment regexes are intentionally exact in many places.
- Several expectations permit operand-order alternatives, which is good for allocator freedom but means the file is focused on opcode shape, not a unique register schedule.

## Test/Build Signals
- There are 37 macro-generated test case(s) in this source file.
- Build/test signals come from DejaGnu directives rather than runtime assertions: `/* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */`.
- The expected instruction set surface in this file is `eor`, `ret`, `mov`, `movprfx`; a passing build therefore confirms that these mnemonics appear in the emitted function bodies with the documented register or immediate forms.
- Named test functions in the file are: `eor_u64_m_tied1`, `eor_u64_m_tied2`, `eor_u64_m_untied`, `eor_x0_u64_m_tied1`, `eor_x0_u64_m_untied`, `eor_1_u64_m_tied1`, `eor_1_u64_m_untied`, `eor_m2_u64_m`, `eor_u64_z_tied1`, `eor_u64_z_tied2`, `eor_u64_z_untied`, `eor_x0_u64_z_tied1`, `eor_x0_u64_z_untied`, `eor_1_u64_z_tied1`, `eor_1_u64_z_untied`, `eor_u64_x_tied1`, `eor_u64_x_tied2`, `eor_u64_x_untied`, `eor_x0_u64_x_tied1`, `eor_x0_u64_x_untied`, `eor_1_u64_x_tied1`, `eor_1_u64_x_untied`, `eor_127_u64_x`, `eor_128_u64_x`, `eor_255_u64_x`, `eor_256_u64_x`, `eor_257_u64_x`, `eor_512_u64_x`, `eor_65280_u64_x`, `eor_m127_u64_x`, `eor_m128_u64_x`, `eor_m255_u64_x`, `eor_m256_u64_x`, `eor_m257_u64_x`, `eor_m512_u64_x`, `eor_m32768_u64_x`, `eor_5_u64_x`.
