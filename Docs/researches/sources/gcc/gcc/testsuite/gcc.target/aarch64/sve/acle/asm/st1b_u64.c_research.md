# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/st1b_u64.c

## Purpose
This file checks narrowing byte stores from `svuint64_t` into `uint8_t` elements. It verifies typed and overloaded `svst1b*` entry points and the address computation sequences that feed `st1b`.

## Important APIs/Data Structures
- Macro scaffolding: `TEST_STORE`. Each invocation pairs a typed ACLE intrinsic with its overloaded alias so the same codegen expectation covers both spellings.
- Intrinsics seen in this file: `svst1b_u64`, `svst1b`, `svcntd`, `svst1b_vnum_u64`, `svst1b_vnum`.
- Type surface: SVE/vector types `svuint64_t`; companion scalar/tuple/NEON types `uint8_t`.
- Key assembly markers in the regex comments: `st1b`, `incb`, `decd`, `cntd`, `madd`, `mul`.

## Control Flow
The generated functions progress from base and scaled-index addressing into positive and negative VL-multiple displacements, then repeat the same matrix for `vnum` entry points including a runtime `x1` case. Covered function labels: `st1b_u64_base`, `st1b_u64_index`, `st1b_u64_1`, `st1b_u64_7`, `st1b_u64_8`, `st1b_u64_m1`, `st1b_u64_m8`, `st1b_u64_m9`, `st1b_vnum_u64_0`, `st1b_vnum_u64_1`, `st1b_vnum_u64_7`, `st1b_vnum_u64_8`, `st1b_vnum_u64_m1`, `st1b_vnum_u64_m8`, `st1b_vnum_u64_m9`, `st1b_vnum_u64_x1`.

## Dependencies
- The file includes only `test_sve_acle.h`; all executable test bodies are macro-generated from that header rather than handwritten in this source.
- DejaGnu directives present here: `{ dg-final { check-function-bodies "**" "" "-DCHECK_ASM" { target { ! ilp32 } } } }`.

## Integration Points
- This source plugs into GCC's AArch64 SVE ACLE assembly tests, so its real integration point is the compiler pipeline from ACLE builtin expansion through final instruction selection.
- The paired typed and overloaded calls make this file a regression guard for both the front-end overload resolver and the backend matcher that emits the final AArch64 SVE opcode form.

## Risks
- The file checks code generation shape but not runtime stores, so it will not catch bugs involving actual memory contents, aliasing, or alignment side effects.
- Several comments explicitly allow alternate legal address materializations, which shows these regexes are intentionally permissive in some spots and therefore do not fully pin down every optimization choice.
- The `! ilp32` guard means ILP32 ABI behavior is out of scope for this file.

## Test/Build Signals
- This source expands to 16 macro-generated test function(s), and every one is consumed by `check-function-bodies` rather than by a runtime harness.
- Build/test gating comes from the embedded DejaGnu directives: { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" { target { ! ilp32 } } } }.
- The source also embeds permissive codegen notes such as: `Moving the constant into a register would also be OK.`.
- The regex comments are the strongest validation signal: if GCC emits a different opcode, predicate form, or address calculation than the one documented here, the testsuite match should fail.
