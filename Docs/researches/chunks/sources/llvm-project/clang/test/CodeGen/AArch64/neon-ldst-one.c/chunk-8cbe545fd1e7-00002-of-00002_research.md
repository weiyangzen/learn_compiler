## `sources/llvm-project/clang/test/CodeGen/AArch64/neon-ldst-one.c`

Partial Clang CodeGen regression test for AArch64 NEON “store one lane” intrinsics. The visible chunk verifies LLVM IR emitted for `vst1_lane_*`, `vst2[q]_lane_*`, `vst3[q]_lane_*`, and `vst4[q]_lane_*` across integer, signed integer, floating, polynomial, and `mfloat8_t` vector types.

Important symbols are the many `test_vst...` wrapper functions. Each calls a single ACLE NEON intrinsic with a fixed lane index, usually the highest valid lane: `15/7/3/1/0` depending on element width and vector size. `vst1_lane_*` lowers visibly to `extractelement` plus scalar `store`; multi-vector stores lower to LLVM AArch64 intrinsics such as `@llvm.aarch64.neon.st2lane.v16i8.p0`, `st3lane.*`, and `st4lane.*`.

The FileCheck expectations also lock ABI-facing details. Tuple vector parameters are represented as arrays like `[2 x <16 x i8>]`, `[3 x <8 x i16>]`, or `[4 x <1 x i64>]`, with `alignstack(16)` for q/128-bit variants and `alignstack(8)` for non-q/64-bit variants. The test checks `extractvalue` decomposition of those tuples before calling the target intrinsic.

Dependencies visible here are Clang’s NEON type/builtin definitions, LLVM IR syntax, FileCheck directives, and AArch64-specific LLVM intrinsics. The source likely depends on setup outside the chunk for includes, target flags, `RUN:` lines, and `ATTR0`, but those are not visible here.

Integration role: this is a broad regression net for Clang’s AArch64 NEON builtin lowering, especially lane immediate handling, tuple ABI lowering, scalar lane extraction, and correct intrinsic selection by element type/count.

Risks/study notes: checks are intentionally exact and may be brittle under benign IR canonicalization changes, especially the repeated bitcast chains for `half`, `float`, `double`, and `<1 x double>` SROA-style inserts. The chunk tests valid constant lanes only; diagnostics for invalid lanes are not covered here. For studying, compare each intrinsic family by arity: `vst2` passes two vectors, `vst3` three, `vst4` four, while lane indices scale with vector lane count.
