## `sources/llvm-project/clang/test/OpenMP/threadprivate_messages.cpp`
- Purpose: negative/edge-case semantic test for `#pragma omp threadprivate`; `// RUN:` drives `clang_cc1` under both `-fopenmp` and `-fopenmp-simd`, with and without `-fnoopenmp-use-tls`, using `-verify` diagnostics on Apple x86_64.
- Important coverage: malformed pragmas, undeclared names, non-static/local/function targets, incomplete/reference/TLS/register variables, namespace/class scope rules, ambiguity, ordering rules, and “must precede references” checks across globals (`a`, `d`, `ns::m`, `o`), class statics (`TestClass::b`), locals in `main`, and templates.
- Integration role: locks parser/Sema behavior for OpenMP `threadprivate` and diagnostic wording/notes; risks are high brittleness to wording/scope-rule changes, but that is intentional. Study note: this file is mostly a taxonomy of forbidden storage-duration/scope combinations.

## `sources/llvm-project/clang/test/OpenMP/tile_ast_print.cpp`
- Purpose: AST-printing/AST-dump/PCH round-trip test for `#pragma omp tile`; `foo1`..`foo8` cover constant sizes, dependent sizes, nested `omp for`, `collapse`, template non-type parameters, and runtime `sizes(a)`.
- Important symbols/configuration: checks for `OMPTileDirective`, `OMPSizesClause`, `OMPForDirective`, `OMPCollapseClause`, and preservation of printed source after serialization; `body(...)` is only a placeholder callee.
- Integration role: validates front-end representation and unparser stability rather than codegen; risk is mostly AST shape or pretty-printer churn. Study note: compare `foo3`/`foo4`/`foo5` to see how `tile` composes differently when inside vs. adjacent to `omp for`.

## `sources/llvm-project/clang/test/OpenMP/tile_codegen.cpp`
- Purpose: primary LLVM IR codegen regression suite for `#pragma omp tile`, with both direct compilation and PCH replay (`CHECK1`/`CHECK2`) on `-std=c++20 -fopenmp`.
- Important symbols/configuration: exercises constructor-time tiling (`S::S()`), plain loops (`foo1`), 2D tiling (`foo2`), `omp for` and `parallel for` composition (`foo3`..`foo6`), dependent template sizes (`foo7`/`tfoo7`), runtime size fallback semantics (`foo8`), and range-based `for` lowering over `data_t` arrays (`foo9`, `foo10`).
- Integration role: verifies lowering strategy into floor/tile induction vars, OpenMP runtime calls (`__kmpc_*`), captured expressions, and loop metadata (`llvm.loop.mustprogress`); risks are check fragility and large-file maintenance cost. Study note: `foo8` is the clearest place showing the runtime guard that clamps non-positive tile sizes to `1`.

## `sources/llvm-project/clang/test/OpenMP/tile_codegen_for_dependent.cpp`
- Purpose: focused IR regression for the case where `#pragma omp for` depends on pre-init code emitted by a preceding `#pragma omp tile`.
- Important symbols/configuration: single `func(int start, int end, int step)` checks ordering of captured trip-count math (`DOTCAPTURE_EXPR_*`, `DOTNEW_STEP`) before `__kmpc_for_static_init_4u`; the comment says “file” but context clearly targets `tile`.
- Integration role: guards a sequencing dependency between loop-transformation lowering and OpenMP worksharing lowering; risk is silent miscompilation if pre-inits move below runtime scheduling setup. Study note: this is a good minimal specimen for understanding how tiled logical iteration space feeds `omp for`.

## `sources/llvm-project/clang/test/OpenMP/tile_codegen_tile_for.cpp`
- Purpose: IR test for stacked loop transformations, specifically two `tile` directives feeding an outer `omp for`.
- Important symbols/configuration: `func` applies `sizes(4)` then `sizes(3)` before worksharing; checks show nested transformed trip-count calculations (`DOTCAPTURE_EXPR_5/7/11/13`) and multiple floor/tile IVs like `DOTFLOOR_0_IV__FLOOR_0_IV_I`.
- Integration role: validates composition of multiple transformation passes before OpenMP scheduling; risk is combinatorial complexity in generated IV math and off-by-one bugs at transformed boundaries. Study note: the variable names expose the transformation stack directly and are useful for reconstructing the lowering algorithm.

## `sources/llvm-project/clang/test/OpenMP/tile_messages.cpp`
- Purpose: negative parser/Sema test suite for `#pragma omp tile` under `-fsyntax-only -Wuninitialized -verify`.
- Important coverage: missing/malformed `sizes` clauses, zero/non-integral sizes, duplicate or unexpected clauses, non-`for` statements, insufficient nested loops for multi-size tiles, non-canonical loop conditions, non-invariant bounds, and template instantiation diagnostics for value/type-dependent sizes.
- Integration role: freezes user-facing diagnostics for the OpenMP tile directive and crash-proofing (`GH139073` undeclared identifier case); risk is deliberate dependence on exact wording and source locations. Study note: template cases show that dependent expressions are still checked for positivity once instantiated.

## `sources/llvm-project/clang/test/OpenMP/unimplemented_clause_messages.cpp`
- Purpose: verifies rejection of OpenMP 6.0/5.1 features that Clang does not implement here, under both `-fopenmp` and `-fopenmp-simd`.
- Important symbols/configuration: tests unsupported `induction(...)`, `apply(...)` on `tile`, nested `apply`, and `taskgraph`; `omp60-*` and `omp51-*` prefixes split expected diagnostics by language version.
- Integration role: protects diagnostic behavior for future-in-spec but not-yet-supported clauses/directives, while also proving implemented `tile sizes(10)` still passes. Risk: once support lands, these tests must be retired or inverted. Study note: extra-token warnings matter here because the parser currently treats these clauses as unexpected syntax attached to otherwise known directives.

## `sources/llvm-project/clang/test/OpenMP/unroll_ast_print.cpp`
- Purpose: AST dump/print/PCH round-trip coverage for `#pragma omp unroll` forms.
- Important symbols/configuration: covers heuristic `unroll`, `full`, `partial` without factor, `partial(4)`, interaction with `omp for`, and template-dependent factors through `OMPUnrollDirective`, `OMPFullClause`, and `OMPPartialClause`.
- Integration role: ensures front-end AST nodes and printer preserve directive flavor and dependent expressions; risk is AST node shape or pretty-printer changes. Study note: `partial` without an argument dumps a null child, which distinguishes heuristic partial-unroll from explicit-factor unroll.

## `sources/llvm-project/clang/test/OpenMP/unroll_codegen_factor.cpp`
- Purpose: IR regression for explicit-factor unroll metadata on a plain loop.
- Important symbols/configuration: `func(start,end,step)` remains structurally unchanged in IR, but the loop metadata must contain `!"llvm.loop.unroll.count", i32 4` plus `!"llvm.loop.unroll.enable"`.
- Integration role: shows OpenMP unroll here is metadata-driven rather than synthetically cloning the loop in Clang IRGen for this case; risk is losing or mis-tagging metadata during lowering. Study note: contrast with `tile` tests, which rewrite loop structure, versus `unroll` here, which only annotates it.

## `sources/llvm-project/clang/test/OpenMP/unroll_codegen_for_collapse_outer.cpp`
- Purpose: IR test for `omp for collapse(2)` where the inner loop carries `#pragma omp unroll partial`.
- Important symbols/configuration: flattened worksharing iteration space is scheduled with `__kmpc_for_static_init_8`, while the inner collapsed dimension is represented via `DOTUNROLLED_IV_J*` and `DOTUNROLL_INNER_IV_J`; loop metadata records unroll count `2`.
- Integration role: validates interaction between OpenMP collapse lowering and partial-unroll expansion of the inner logical dimension; risk is wrong reconstruction of `(i,j)` from flattened IVs. Study note: this file is the clearest example of collapse math interleaving with unroll chunking.

## `sources/llvm-project/clang/test/OpenMP/unroll_codegen_for_partial.cpp`
- Purpose: IR regression for `#pragma omp for` immediately followed by `#pragma omp unroll partial` on a single loop.
- Important symbols/configuration: worksharing uses `__kmpc_for_static_init_4u`; unrolling is materialized as chunked IVs (`DOTUNROLLED_IV_I*`, `DOTUNROLL_INNER_IV_I`) with implicit factor `2`, and loop metadata records only `unroll.count = 2`.
- Integration role: checks that OpenMP worksharing happens over unrolled chunks rather than original iterations; risk is fencepost errors in the inner guard `(chunk start + 2)` vs. original trip count. Study note: unlike explicit-factor tests, the default partial form does not attach `unroll.enable` metadata here because Clang has already structurally expanded the chunked loop.

## `sources/llvm-project/clang/test/OpenMP/unroll_codegen_full.cpp`
- Purpose: IR test for `#pragma omp unroll full` on a simple constant-bounds loop.
- Important symbols/configuration: the generated loop body is unchanged structurally, but metadata must include `!"llvm.loop.unroll.full"` alongside `mustprogress`.
- Integration role: confirms that full unroll is expressed as loop metadata at this stage, leaving the actual unroll decision to later LLVM passes; risk is metadata omission/regression. Study note: this is the simplest reference file for mapping unroll pragma flavor to LLVM loop metadata.

## `sources/llvm-project/clang/test/OpenMP/unroll_codegen_heuristic.cpp`
- Purpose: IR regression for bare `#pragma omp unroll` on a runtime-bounds loop.
- Important symbols/configuration: the loop lowers normally and carries `!"llvm.loop.unroll.enable"` plus `mustprogress`, with no fixed count.
- Integration role: distinguishes heuristic unroll from `full` and `partial(N)` encodings; risk is conflating these modes in metadata generation. Study note: compare directly against `unroll_codegen_partial.cpp` and `unroll_codegen_factor.cpp` to see the three metadata strategies.

## `sources/llvm-project/clang/test/OpenMP/unroll_codegen_parallel_for_factor.cpp`
- Purpose: IR regression for `parallel for` combined with explicit-factor `unroll partial(7)`.
- Important symbols/configuration: outer `func` forks with `__kmpc_fork_call`; outlined worker performs `__kmpc_for_static_init_4u`, computes chunk count from the logical iteration count, and iterates with `DOTUNROLLED_IV_I*`/`DOTUNROLL_INNER_IV_I`; loop metadata records unroll count `7`.
- Integration role: validates that unroll transformation survives outlining into the OpenMP worker and uses shared parameter captures correctly; risk is mismatch between parent argument capture and worker-side trip-count math. Study note: this is the parallel analogue of `unroll_codegen_for_partial.cpp`, but with an explicit factor and outlined context.

## `sources/llvm-project/clang/test/OpenMP/unroll_codegen_partial.cpp`
- Purpose: IR regression for standalone `#pragma omp unroll partial` on a plain loop.
- Important symbols/configuration: unlike heuristic/full modes, Clang expands the loop into chunked inner/outer IVs for implicit factor `2`; metadata carries `!"llvm.loop.unroll.enable"` on the inner loop.
- Integration role: captures the default partial-unroll lowering policy without OpenMP worksharing involvement; risk is off-by-one handling in the guard that limits the last chunk to the original trip count. Study note: this is the best minimal baseline before layering `omp for` or `parallel for` on top.
