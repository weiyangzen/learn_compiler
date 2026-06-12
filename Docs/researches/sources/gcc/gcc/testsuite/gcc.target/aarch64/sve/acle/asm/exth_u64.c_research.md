# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/exth_u64.c

## Purpose
- sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/exth_u64.c is a GCC AArch64 SVE ACLE assembly test for the exth_u64 intrinsic family.
- The file exercises merge (`_m`), zeroing (`_z`), and don't-care (`_x`) forms with tied and untied operands so sign/zero extension stays correct across predicate policies.
- Its role is not runtime validation; it verifies compiler code generation by pairing ACLE calls with regex-style assembly expectations embedded in block comments and enforced by DejaGnu directives.

## Important APIs/Data Structures
- Primary ACLE entry points used here: `svexth_u64_m`, `svexth_m`, `svexth_u64_z`, `svexth_z`, `svexth_u64_x`, `svexth_x`.
- Vector and tuple types visible in the file: `svuint64_t`.
- Macro harnesses drive function emission rather than hand-written functions; this file uses `TEST_UNIFORM_Z`.
- Assembly mnemonics explicitly named by the expectations: `uxth`, `ret`, `mov`, `movprfx`, `and`.

## Control Flow
- Each test block starts with an assembly comment naming the synthesized function and the instruction sequence that `check-function-bodies` must match.
- A macro invocation then supplies the typed return shape and one or two ACLE spellings, typically the suffixed intrinsic and the overloaded form, so both lower through the same backend path.
- Per function, predicate policy establishes the initial destination state, then the backend emits sign- or zero-extension from the narrower subelement width into the wider lane width.

## Dependencies
- Direct source dependency: #include "test_sve_acle.h", which supplies the macro harness and declarations needed for the ACLE tests.
- Test harness directives in this file: `/* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */`.
- The file depends on GCC being configured with AArch64 SVE ACLE support and on the DejaGnu `check-function-bodies` mechanism that compares emitted assembly against the comment regexes.

## Integration Points
- Integration is through the GCC testsuite path itself: the file is one node in the `gcc.target/aarch64/sve/acle/asm` corpus and is meant to be run alongside sibling intrinsic-lowering tests.
- Within the compiler pipeline, it touches the ACLE front-end builtin mapping, overload resolution where the overloaded form is present, register allocation decisions around tied operands, and final AArch64 assembly printing.

## Risks
- The tests are assembly-pattern based, so legitimate backend rewrites can fail the file even when semantics stay correct; the comment regexes are intentionally exact in many places.

## Test/Build Signals
- There are 8 macro-generated test case(s) in this source file.
- Build/test signals come from DejaGnu directives rather than runtime assertions: `/* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */`.
- The expected instruction set surface in this file is `uxth`, `ret`, `mov`, `movprfx`, `and`; a passing build therefore confirms that these mnemonics appear in the emitted function bodies with the documented register or immediate forms.
- Named test functions in the file are: `exth_u64_m_tied12`, `exth_u64_m_tied1`, `exth_u64_m_tied2`, `exth_u64_m_untied`, `exth_u64_z_tied1`, `exth_u64_z_untied`, `exth_u64_x_tied1`, `exth_u64_x_untied`.
