## `sources/llvm-project/clang/test/OpenMP/for_simd_reduction_messages.cpp`
Purpose: negative test matrix for `#pragma omp for simd reduction(...)` parsing and semantic checking across OpenMP 4.5, 5.0, 5.2, and 6.0, under both `-fopenmp` and `-fopenmp-simd`.

Important symbols/configuration: dense `// RUN:` matrix with version-specific `-verify=expected,omp45|omp50|omp52|omp60`; helper types `S1`..`S6`, globals `a/b/c/f`, `threadprivate(h)`, namespace alias `B::x`, and template `tmain<T>` are all crafted to trigger specific diagnostics on incomplete types, constness, private operators/constructors, overloaded assignment, reference aliasing, and data-sharing rules. It also probes `allocate(...)`, `reduction(task, ...)`, deprecated `-` reduction handling in 5.2, and `_OPENMP <= 202111` behavior.

Dependencies/integration role: exercises Clang OpenMP parser + Sema + C++ overload/access control, and checks version-gated wording/behavior. This is a regression anchor for clause grammar, reduction identifier validation, and shared/private/reference-object consistency rules.

Risks/study notes: highly brittle to diagnostic wording and note counts; many failures depend on subtle C++ lookup and template instantiation paths. Study the split between syntax errors, operator-type validation, and data-sharing diagnostics, especially where the same source line carries different expectations by OpenMP version.

## `sources/llvm-project/clang/test/OpenMP/for_simd_safelen_messages.cpp`
Purpose: verifies parsing and semantic diagnostics for `safelen(...)` on `omp for simd`.

Important symbols/configuration: template `tmain<T,S,N,ST>` plus `main` cover missing parentheses, empty clauses, non-ICE expressions, nonpositive values, duplicate `safelen`, type-name misuse (`S`, `S1`), assignment expressions, and valid constant expressions. The tests run in full OpenMP and simd-only modes, across C++98/C++11.

Dependencies/integration role: targets the OpenMP clause parser and constant-expression checking in Clang Sema, including template-dependent and language-version-sensitive diagnostics.

Risks/study notes: many expectations hinge on whether an expression is value-dependent versus immediately diagnosable. The file is useful for understanding how OpenMP clause arguments reuse C++ integral-constant-expression rules.

## `sources/llvm-project/clang/test/OpenMP/for_simd_scan_codegen.cpp`
Purpose: codegen regression for OpenMP `reduction(inscan, ...)` plus `#pragma omp scan inclusive/exclusive` on `for simd`.

Important symbols/configuration: `baz(int n)` uses static `a[10]` and `b`, then two scan forms. FileCheck asserts IR structure for private buffers, per-iteration staging arrays, inclusive/exclusive scan phases, prefix-sum style tree reduction (`log2`, `ceil`, power-of-two loop), `llvm.memcpy`, `stacksave/stackrestore`, and runtime calls like `__kmpc_for_static_init_4`/`__kmpc_barrier`. Separate `SIMD-ONLY0` runs assert absence of runtime offloading/OpenMP runtime calls in simd-only mode.

Dependencies/integration role: validates Clang lowering for new scan semantics, array-section reductions, and phase splitting inside generated loops. Also checks PCH round-trip stability.

Risks/study notes: very implementation-shaped; even harmless IR refactors can break it. Useful for studying how Clang linearizes scan into buffer capture + tree accumulation + replay phases.

## `sources/llvm-project/clang/test/OpenMP/for_simd_schedule_messages.cpp`
Purpose: negative tests for `schedule(...)` on `omp for simd`.

Important symbols/configuration: template `tmain<T,S,N,ST>` and `main` cover missing/invalid kinds, malformed chunks, forbidden `runtime,3`, duplicate `schedule`, nonpositive chunk sizes, bad identifier use (`S`, `S1`), non-integral chunk expressions, and extra-token recovery. Accepted kinds explicitly include `static`, `dynamic`, `guided`, `auto`, `runtime`, `monotonic`, `nonmonotonic`, `simd`.

Dependencies/integration role: exercises parser recovery plus semantic validation of chunk expressions for the `schedule` clause in combined worksharing+simd constructs.

Risks/study notes: this is mainly grammar/semantic coverage, not runtime scheduling behavior. The diagnostic text encodes the accepted keyword set, so language changes will require synchronized updates.

## `sources/llvm-project/clang/test/OpenMP/for_simd_simdlen_messages.cpp`
Purpose: diagnostics test for `simdlen(...)` on `omp for simd`, parallel to the `safelen` suite.

Important symbols/configuration: template and non-template cases validate missing parentheses, empty clauses, non-ICE expressions, nonpositive values, duplicate clauses, type-name misuse, assignment expressions, and valid constant arguments. `tmain<int,char,-1,-2>` is intentionally used to force instantiation-side failures.

Dependencies/integration role: covers OpenMP clause parsing and constant-expression enforcement for vector length selection in Clang.

Risks/study notes: near-duplicate of `safelen` tests, so divergence between them often signals parser/Sema inconsistency. Good comparison point for how similar clause grammars are implemented.

## `sources/llvm-project/clang/test/OpenMP/force-usm.c`
Purpose: device IR regression for `-fopenmp-force-usm` versus default mapping behavior on AMDGPU offload.

Important symbols/configuration: host/device two-stage compile, `REQUIRES: amdgpu-registered-target`, global `GI`, declared-target pointer `pGI`, and a `target map(pGI[:1], GI)` region. `CHECK-USM` expects device code to access `pGI` through `@pGI_decl_tgt_ref_ptr`; `CHECK-DEFAULT` expects direct access via device global `@pGI`.

Dependencies/integration role: tests interaction among Clang offload compilation, host IR import (`-fopenmp-host-ir-file-path`), declare target metadata, and unified shared memory lowering.

Risks/study notes: ABI-sensitive and target-specific. The key behavioral distinction is whether mapped pointer storage is treated as a referenced host pointer under forced USM versus regular mapped device-side storage.

## `sources/llvm-project/clang/test/OpenMP/function-attr.cpp`
Purpose: verifies that helper/runtime-generated functions for OpenMP carry expected function attributes, specifically stack protector strength.

Important symbols/configuration: template `S<T>` forces nontrivial task-private handling; `foo1`, `foo2`, and `foo3` trigger copyprivate, task-private mapping/destructor entry points, and reduction helper generation. FileCheck ties those internal helpers to attribute bundles containing `sspstrong`.

Dependencies/integration role: guards IR attribute propagation from frontend codegen options (`-stack-protector 2`) into synthesized OpenMP helper functions, not just user-visible functions.

Risks/study notes: helper symbol names are compiler-internal and can drift. The test is narrow but important for security/ABI consistency of outlined helper routines.

## `sources/llvm-project/clang/test/OpenMP/fuse_ast_print.cpp`
Purpose: AST dump and pretty-printer coverage for OpenMP 6.0 `#pragma omp fuse`.

Important symbols/configuration: `foo1`..`foo10` cover plain fuse blocks, nesting under `omp unroll`, template parameters in `partial(...)` and `looprange(...)`, C++ range-for participation, nested fuse regions, and template instantiations (`tfoo3`, `tfoo4`, `tfoo9`). Checks assert presence of `OMPFuseDirective`, `OMPLooprangeClause`, `OMPUnrollDirective`, and stable printed source after PCH round-trip.

Dependencies/integration role: validates parser/AST representation/unparsing for a new loop transformation directive.

Risks/study notes: purely structural; it does not validate legality or codegen. Useful for seeing what constructs Clang treats as members of a “loop sequence” for fuse.

## `sources/llvm-project/clang/test/OpenMP/fuse_codegen.cpp`
Purpose: LLVM IR regression for OpenMP 6.0 `fuse` lowering, including nested fuse and `looprange`.

Important symbols/configuration: `foo1`..`foo5` cover two-loop fusion, templated loop bounds/steps, reverse-style loops, nested fused regions, range-for loops over arrays, and `looprange(2,2)` partial fusion. FileCheck asserts the generated scalar control-flow pattern: trip-count capture, max-trip selection (`DOTOMP_FUSE_MAX`), unified fused index, per-loop guarded execution, and preservation of `llvm.loop.mustprogress` metadata. Both direct compile and PCH replay are checked.

Dependencies/integration role: tests frontend lowering for `fuse` before any later optimization, including canonicalization of disparate loop forms into a shared index space.

Risks/study notes: very IR-shape dependent. The checks expose Clang’s current fusion strategy: compute each loop’s logical trip count, iterate to the maximum, and guard each original body independently.

## `sources/llvm-project/clang/test/OpenMP/fuse_messages.cpp`
Purpose: semantic diagnostics for OpenMP 6.0 `fuse`.

Important symbols/configuration: invalid cases include non-loop statements after `fuse`, mixed loop/non-loop block contents, forbidden `omp for` as a loop-generating construct here, missing statements, unexpected clauses like `final`, noncanonical loop increments, empty loop sequences, `omp unroll full` interaction, and `looprange` bounds/extent checking. Template functions cover non-dependent, value-dependent, and type-dependent `looprange` diagnostics with instantiation notes.

Dependencies/integration role: exercises parser and semantic validation for loop-sequence formation and `looprange` clause checking.

Risks/study notes: the file reveals that nested transformations contribute to loop counting, and that `looprange` overflow diagnostics are computed against the transformed sequence, not just syntactic top-level loops.

## `sources/llvm-project/clang/test/OpenMP/generic_loop_ast_print.cpp`
Purpose: AST/pretty-print coverage for `#pragma omp loop` (“generic loop”) constructs.

Important symbols/configuration: template `templ_foo<T,C>` and `test()` exercise `collapse`, `reduction`, `lastprivate`, `bind(thread|parallel|teams)`, `order(concurrent)`, and nesting inside `target teams distribute parallel for`, `target teams`, `target`, and `teams`. Checks assert `OMPGenericLoopDirective` and related clause nodes survive AST dump and PCH round-trip, including explicit template specialization printing.

Dependencies/integration role: validates source-to-AST and AST-to-source fidelity for generic loop directives and nested target/team compositions.

Risks/study notes: this is structural coverage only. It is a good reference for how generic loop directives are represented when attached beneath other OpenMP constructs.

## `sources/llvm-project/clang/test/OpenMP/generic_loop_codegen.cpp`
Purpose: IR regression for `#pragma omp loop collapse(2) reduction(+:z) lastprivate(j) bind(thread)`.

Important symbols/configuration: single function `foo(int t)` is lowered into a collapsed linear iteration space with captured bounds, computed flattened trip count, reconstructed `i/j` from the flattened IV, private reduction accumulator `Z13`, and final write-back to `j` and `z`. Both normal compile and PCH replay are checked, including vectorization access-group metadata.

Dependencies/integration role: verifies frontend codegen for generic loop canonicalization, collapse math, reduction privatization, and lastprivate restoration without involving full parallel runtime outlining.

Risks/study notes: implementation-heavy; even internal IV reconstruction refactors can break it. Useful for studying how Clang flattens nested loops for generic loop codegen.

## `sources/llvm-project/clang/test/OpenMP/generic_loop_messages.cpp`
Purpose: semantic diagnostics for `#pragma omp loop`.

Important symbols/configuration: covers non-loop statements after the directive, illegal close nesting of `barrier`, `masked`, and `ordered` regions inside `loop`, duplicate/invalid `bind`, invalid `bind(teams)` placement under plain `target`, missing loops under `collapse`, invalid `order(foo)`, undeclared variables in `private`/`reduction`, and `lastprivate` restrictions to actual associated iteration variables. Template `templ_test<T,C>` ensures collapse and lastprivate errors survive instantiation.

Dependencies/integration role: checks OpenMP 5.x nesting rules and generic-loop-specific clause semantics in Clang Sema.

Risks/study notes: this file is a concise map of where `omp loop` behaves like a worksharing/loop region versus where it has unique restrictions, especially around `lastprivate` and `bind`.

## `sources/llvm-project/clang/test/OpenMP/groupprivate_ast_print.cpp`
Purpose: AST coverage for OpenMP 6.0 `#pragma omp groupprivate`.

Important symbols/configuration: tests globals, static data member `St1::b`, static local in template `foo<T>()`, and static local in `main`. FileCheck looks for `OMPGroupPrivateDeclAttr` on declarations and matching `OMPGroupPrivateDecl` nodes with `DeclRefExpr` targets.

Dependencies/integration role: validates parsing and AST attachment for the new `groupprivate` directive in both full OpenMP and simd-only modes, on Darwin and Linux triples.

Risks/study notes: no semantic stress here; it is focused on declaration attachment and AST node emission. It shows `groupprivate` is modeled as declaration-affecting metadata rather than a statement-like region.

## `sources/llvm-project/clang/test/OpenMP/groupprivate_messages.cpp`
Purpose: negative tests for `groupprivate` syntax and semantics.

Important symbols/configuration: covers malformed clauses, extra-token recovery, undeclared names, member expressions/non-identifiers, incomplete types, reference types, class-scope misuse, namespace ambiguity, initialized `const` variables, nonstatic functions/locals, scope-placement rules, “must precede all references,” and illegal placement as an immediate substatement. The file also checks scope-sensitive handling of static data members and anonymous-namespace collisions.

Dependencies/integration role: exercises parser + declaration-context rules for the new directive, with `-emit-llvm` to ensure semantic acceptance is sufficient for codegen.

Risks/study notes: heavily scope-dependent. The most important semantic theme is that `groupprivate` behaves like a declaration-associated directive with strict placement and storage-duration constraints.

## `sources/llvm-project/clang/test/OpenMP/host-ir-file-vfs.c`
Purpose: regression that `-fopenmp-host-ir-file-path` respects VFS overlays.

Important symbols/configuration: uses `split-file` to create `host.c`, `device.c`, and `vfs.json.in`; rewrites the overlay to map `%t/virtual/host.bc` to the real `%t/host.bc`; then compiles device code with `-fopenmp-is-target-device` and `-ivfsoverlay`. `expected-no-diagnostics` is the success criterion.

Dependencies/integration role: targets Clang driver/frontend file lookup for host IR import in offload builds, specifically through the virtual filesystem layer.

Risks/study notes: minimal source content by design; the test is about path resolution, not IR semantics. If it fails, likely causes are VFS handling, host-IR loading, or offload path plumbing rather than OpenMP semantics.
