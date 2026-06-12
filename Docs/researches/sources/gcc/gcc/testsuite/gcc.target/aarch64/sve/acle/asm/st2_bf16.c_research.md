# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/st2_bf16.c

## Purpose
This file validates pair-store lowering for `svbfloat16x2_t` to `bfloat16_t` elements. The tests compare typed `svst2_bf16` entry points with overloaded aliases and verify both the tuple-store opcode (`st2h`) and the address formation chosen for contiguous and vnum-based accesses.

## Important APIs/Data Structures
- Macro scaffolding: `TEST_STORE`. Each invocation pairs a typed ACLE intrinsic with its overloaded alias so the same codegen expectation covers both spellings.
- Intrinsics seen in this file: `svst2_bf16`, `svst2`, `svcnth`, `svst2_vnum_bf16`, `svst2_vnum`.
- Type surface: SVE/vector types `svbfloat16x2_t`; companion scalar/tuple/NEON types `bfloat16_t`.
- Key assembly markers in the regex comments: `st2h`, `incb`, `decb`, `addvl`, `cntb`, `madd`.

## Control Flow
The generated functions progress from base and indexed addressing into positive and negative VL-multiple displacements, then repeat the same matrix for explicit `vnum` entry points including a runtime `x1` vnum case. Covered function labels: `st2_bf16_base`, `st2_bf16_index`, `st2_bf16_1`, `st2_bf16_2`, `st2_bf16_14`, `st2_bf16_16`, `st2_bf16_m1`, `st2_bf16_m2`, `st2_bf16_m16`, `st2_bf16_m18`, `st2_vnum_bf16_0`, `st2_vnum_bf16_1`, `st2_vnum_bf16_2`, `st2_vnum_bf16_14`, `st2_vnum_bf16_16`, `st2_vnum_bf16_m1`, `st2_vnum_bf16_m2`, `st2_vnum_bf16_m16`, `st2_vnum_bf16_m18`, `st2_vnum_bf16_x1`.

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
- This source expands to 20 macro-generated test function(s), and every one is consumed by `check-function-bodies` rather than by a runtime harness.
- Build/test gating comes from the embedded DejaGnu directives: { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" { target { ! ilp32 } } } }.
- The source also embeds permissive codegen notes such as: `Moving the constant into a register would also be OK.`; `Using MUL to calculate an index would also be OK.`.
- The regex comments are the strongest validation signal: if GCC emits a different opcode, predicate form, or address calculation than the one documented here, the testsuite match should fail.
