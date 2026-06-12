# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/dupq_u8.c

## Purpose
- sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/dupq_u8.c is a GCC AArch64 SVE ACLE assembly test for the dupq_u8 intrinsic family.
- The file enumerates 8 constant-pattern constructors, each checking whether GCC selects a compact immediate move or a literal-pool replication sequence for the named byte/halfword/word/qword pattern.
- Its role is not runtime validation; it verifies compiler code generation by pairing ACLE calls with regex-style assembly expectations embedded in block comments and enforced by DejaGnu directives.

## Important APIs/Data Structures
- Primary ACLE entry points used here: `svdupq_n_u8`, `svdupq_u8`.
- Vector and tuple types visible in the file: `svuint8_t`.
- Macro harnesses drive function emission rather than hand-written functions; this file uses `TEST_UNIFORM_Z`.
- Assembly mnemonics explicitly named by the expectations: `mov`, `ret`, `movi`, `dup`, `ld1rqb`.

## Control Flow
- Each test block starts with an assembly comment naming the synthesized function and the instruction sequence that `check-function-bodies` must match.
- A macro invocation then supplies the typed return shape and one or two ACLE spellings, typically the suffixed intrinsic and the overloaded form, so both lower through the same backend path.
- Control flow is trivial per function: materialize the requested constant pattern, return it, and let the scan distinguish immediate move forms from literal-pool replication (`ld1rq*`) fallbacks.

## Dependencies
- Direct source dependency: #include "test_sve_acle.h", which supplies the macro harness and declarations needed for the ACLE tests.
- Test harness directives in this file: `/* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */`.
- The file depends on GCC being configured with AArch64 SVE ACLE support and on the DejaGnu `check-function-bodies` mechanism that compares emitted assembly against the comment regexes.

## Integration Points
- Integration is through the GCC testsuite path itself: the file is one node in the `gcc.target/aarch64/sve/acle/asm` corpus and is meant to be run alongside sibling intrinsic-lowering tests.
- Within the compiler pipeline, it touches the ACLE front-end builtin mapping, overload resolution where the overloaded form is present, register allocation decisions around tied operands, and final AArch64 assembly printing.
- The constant-construction files integrate with constant pool formation and immediate recognizers, because the expected opcode changes once the literal cannot be encoded directly.

## Risks
- The tests are assembly-pattern based, so legitimate backend rewrites can fail the file even when semantics stay correct; the comment regexes are intentionally exact in many places.
- Coverage is selective rather than exhaustive: it samples representative constant shapes, so an encoding regression on an unlisted pattern could slip by.

## Test/Build Signals
- There are 8 macro-generated test case(s) in this source file.
- Build/test signals come from DejaGnu directives rather than runtime assertions: `/* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */`.
- The expected instruction set surface in this file is `mov`, `ret`, `movi`, `dup`, `ld1rqb`; a passing build therefore confirms that these mnemonics appear in the emitted function bodies with the documented register or immediate forms.
- Named test functions in the file are: `dupq_54h_u8`, `dupq_2560h_u8`, `dupq_5120s_u8`, `dupq_1ff00s_u8`, `dupq_96db_u8`, `dupq_7755h_u8`, `dupq_729a0000s_u8`, `dupq_pool_u8`.
