# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/st3_mf8.c

## Purpose
- This file is a GCC AArch64 SVE ACLE assembly test for `st3` on mfloat8 floating-point data. It exists to prove that the corresponding intrinsic family lowers to `st3b` and that equivalent typed and overloaded spellings generate the same final instruction shape.
- Its real subject is address selection rather than runtime behavior. The named test cases enumerate base addressing, register-indexed addressing, positive and negative vector-length-relative displacements, explicit `vnum` variants, and a variable-`vnum` path so the compiler is forced through every relevant addressing mode for this element width.
- The file stresses three-register tuple stores, including immediates such as `3`, `21`, `24`, `-3`, `-24`, and `-27`, which probe both the immediate window and the point where `addvl` becomes necessary.

## Important APIs/Data Structures
- ACLE typed intrinsics `st3v?` forms are exercised through `svst3_mf8`, the overloaded `svst3`, `svst3_vnum_mf8`, and overloaded `svst3_vnum`; each test passes a `svmfloat8x3_t` tuple object and a predicate to the store helper macro.
- The tuple payload uses `svmfloat8x3_t` over `mfloat8_t` lanes, mapping to `3` consecutive SVE Z registers in the expected assembly (`st3b` with `3` source registers).
- Address arithmetic is expressed in C with pointer addition, `svcntb()`-scaled offsets, and `vnum` arguments; the test relies on the front end and middle end preserving those patterns until AArch64 SVE lowering can choose the right addressing form.

## Control Flow
- The file has no imperative runtime control flow. Its effective control flow is the ordered list of macro instantiations, where each block first embeds a regular-expression assembly oracle in a comment and then instantiates a tiny wrapper function through `TEST_STORE`.
- Each wrapper computes one addressing expression and calls both the typed intrinsic and the overloaded intrinsic. The DejaGNU `check-function-bodies` harness later compiles those wrappers with `-DCHECK_ASM` and matches the emitted function bodies against the adjacent comment patterns for `st3b`.
- The second half of the file repeats the same coverage via explicit `vnum` entry points, separating “pointer already adjusted in C” cases from “base pointer plus logical vector number” cases while expecting the same machine addressing forms where legal.
- The final variable-`vnum` case passes a runtime `x1` multiplier. GCC is expected to materialize the scaled vector-length offset using `cntb` plus `madd`, or one of the explicitly permitted equivalent sequences for byte-sized and mfloat8 tuples.
- Large-magnitude displacements switch from directly encodable immediate addressing to helper instructions like `addvl`, which is precisely what the surrounding regexes are checking.
- Some near-boundary offsets are intentionally written in a way that allows GCC to choose `incb` or `decb` instead of forming a literal displacement, and the comments document that those alternatives are acceptable.

## Dependencies
- The only direct include is `test_sve_acle.h`, which supplies the `TEST_STORE` macro, ACLE declaration context, register naming conventions (`p0`, `x0`, `x1`, `z0`...), and the `CHECK_ASM` build mode used by the DejaGNU scan.
- The file also depends on GCC’s DejaGNU testsuite harness through the leading `dg-final` directive. The harness compiles the wrapper functions and runs `check-function-bodies` over the emitted assembly rather than executing the code.
- The test is target-gated with `{ target { ! ilp32 } }` because the expected pointer-sized addressing forms and regexes assume the non-ILP32 AArch64 data model used by these SVE asm checks.

## Integration Points
- This file plugs into the `gcc.target/aarch64/sve/acle/asm` corpus, where each source isolates one ACLE intrinsic family and one element type so regressions can be tied to a narrow lowering path.
- It integrates front-end overload resolution, SVE builtin expansion, AArch64 addressing-mode selection, and final assembly printing. A failure here usually points to a regression in one of those layers rather than in generic execution semantics.
- Because the typed and overloaded forms are checked side by side, the file also acts as a consistency test for the ACLE overloaded intrinsic wrappers for mfloat8 floating-point stores.

## Risks
- The strongest risk is brittleness around instruction-selection rewrites. If GCC starts preferring a semantically equivalent but regex-incompatible address sequence, this test will fail even when code generation is still correct.
- The file is intentionally narrow: it only validates `st3b` lowering for mfloat8 floating-point under the specific predicates and register arrangements encoded by the helper macros, so it cannot detect runtime memory-ordering issues, aliasing problems, or miscompilations in untested addressing shapes.
- Tuple-store tests are especially sensitive to register grouping and operand formatting. Small assembler printer changes, especially around range syntax or alternative register-pair formatting, can cause noisy failures.
- This file already encodes tolerated alternatives for alternative register-materialized address sequences, which reduces false positives but also signals that this lowering path has multiple acceptable code-generation shapes.

## Test/Build Signals
- The build signal is the top-level `dg-final` directive, which runs `check-function-bodies` under `-DCHECK_ASM`. Passing means every wrapper function’s emitted assembly matched its nearby regex oracle.
- Test density is high for a single file: `24` wrapper functions are instantiated, covering base/indexed access, signed VL-relative offsets, explicit `vnum` entry points, and one runtime `vnum` case.
- Relevant directives present in the source: `{ dg-final { check-function-bodies "**" "" "-DCHECK_ASM" { target { ! ilp32 } } } }`.
