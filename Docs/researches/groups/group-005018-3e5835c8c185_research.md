## `sources/llvm-project/clang/test/AST/ast-dump-linkage.cpp`
- **Purpose:** Exhaustive AST-dump regression for C++ linkage classification across aliases, unnamed/named tags, enums, decomposition declarations, variable templates, local `extern` redecls, friends, member declarations, nested types, and namespace aliases.
- **Important symbols/config:** `%clang_cc1 -ast-dump -std=c++2c`; heavy `FileCheck` coverage for `external-linkage`, `internal-linkage`, `implicit-inline`, `friend_undeclared`, `owns_tag`, `VarTemplateSpecializationDecl`, `BindingDecl`, `CXXMethodDecl`, and `NamespaceAliasDecl`.
- **Dependencies/integration:** Self-contained except for a local `std::initializer_list` stub enabling structured binding of `{3,4}`. This file exercises Clang AST printing rather than semantic codegen; it is tied directly to AST node spelling and linkage rules.
- **Risks/study notes:** Multiple `FIXME`s mark known mismatches or duplication in dumps: unnamed-enum linkage, duplicate `BindingDecl`/`VarTemplateSpecializationDecl`, consteval linkage questions, and friend declarations being printed with linkage even though they do not bind names.

## `sources/llvm-project/clang/test/AST/ast-dump-lookups.cpp`
- **Purpose:** Verifies the relationship between ordinary AST dumps, lookup-table dumps, combined dumps, and `#pragma clang __debug dump` behavior for a namespace and several expressions.
- **Important symbols/config:** Three `RUN` modes cover `-ast-dump`, `-ast-dump-lookups`, and both together; a fourth enables `PRAGMA` plus `-verify`. Key entities are `namespace Test`, `TypedefDecl T`, redeclared `VarDecl a`, ADL call `foo(Test::S{})`, member operator lookup, dependent-expression warnings, and specialization `S<wchar_t>::str`.
- **Dependencies/integration:** Depends on Clang debug pragma handling and `StoredDeclsMap` printing. The test integrates namespace lookup dumping with semantic expression dumping, including ADL and dependent contexts.
- **Risks/study notes:** The expected output distinguishes “primary DeclContext” vs full stored-map output, so minor dump formatting changes are brittle. Good file to study if you need how Clang exposes lookup state separately from declaration traversal.

## `sources/llvm-project/clang/test/AST/ast-dump-macro-json.c`
- **Purpose:** Checks JSON AST location fidelity for declarations produced through macro substitution, macro-argument expansion, token pasting, and `__COUNTER__`.
- **Important symbols/config:** `%clang_cc1 -ast-dump=json`; macros `FOO`, `BAR`, `BING`, `BLIP`, `BLAP`; expected JSON fields include `spellingLoc`, `expansionLoc`, `isMacroArgExpansion`, `<scratch space>`, `previousDecl`, and mangled function names `frobble`, `quux`, `foo0`, `foo1`.
- **Dependencies/integration:** Coupled to Clang’s source-manager serialization in JSON dumps and to `gen_ast_dump_json_test.py`-generated checks. Demonstrates how macro-origin info is surfaced for tooling consumers.
- **Risks/study notes:** Very sensitive to source-location formatting and scratch-space behavior. Useful when studying AST JSON consumers that need precise macro provenance instead of only final token locations.

## `sources/llvm-project/clang/test/AST/ast-dump-msp430-attr.c`
- **Purpose:** Minimal regression for MSP430-specific interrupt attribute AST dumping, including PCH serialization/deserialization.
- **Important symbols/config:** Runs once directly and once through `-emit-pch` / `-include-pch`; checks `MSP430InterruptAttr` attached to `FunctionDecl Test` declared with `__attribute__((interrupt(12)))`.
- **Dependencies/integration:** Depends on target triple `msp430-unknown-unknown` and Clang attribute serialization. Integration role is target-specific AST attribute stability.
- **Risks/study notes:** Tiny but ABI-relevant: target attributes affect calling convention and interrupt semantics. Good probe for whether target attrs survive AST import unchanged.

## `sources/llvm-project/clang/test/AST/ast-dump-namespace-json.cpp`
- **Purpose:** Verifies JSON AST emission for normal, anonymous, inline, and nested namespace declarations in C++20-style syntax.
- **Important symbols/config:** `%clang_cc1 -std=c++2a -ast-dump=json`; namespaces `foo`, anonymous namespace, `bar::__1`, `baz::quux`, and `quux::inline frobble`; checks `name`, `isInline`, `isNested`, and nested `inner` arrays.
- **Dependencies/integration:** Depends on Clang’s JSON dumper and modern namespace syntax parsing. This is tooling-facing coverage for namespace metadata in JSON AST output.
- **Risks/study notes:** The anonymous namespace is represented both with missing `name` info and then `name: ""`; consumers need to tolerate that shape. Good reference for nested namespace JSON layout.

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-atomic.c`
- **Purpose:** Confirms that `#pragma omp atomic` lowers to an `OMPAtomicDirective` around the increment expression in the AST.
- **Important symbols/config:** `%clang_cc1 -fopenmp -ast-dump`; uses `-implicit-check-not=openmp_structured_block`; the core checked nodes are `FunctionDecl test`, `ParmVarDecl i`, `OMPAtomicDirective`, `UnaryOperator '++'`, and `DeclRefExpr i`.
- **Dependencies/integration:** Depends on OpenMP parsing and AST node emission for standalone directives inside function bodies.
- **Risks/study notes:** This is intentionally narrow: it checks AST shape, not semantic restrictions of atomic regions. Useful baseline for directive-node placement.

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-barrier.c`
- **Purpose:** Verifies AST representation of the standalone OpenMP barrier directive.
- **Important symbols/config:** `%clang_cc1 -fopenmp -ast-dump`; expects `OMPBarrierDirective ... openmp_standalone_directive` inside `test`.
- **Dependencies/integration:** Exercises standalone-directive parsing, distinct from structured-block directives.
- **Risks/study notes:** The `openmp_standalone_directive` marker is the important contract here; if dumping changes, tests depending on directive classification will move.

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-begin-declare-variant-varying-return.c`
- **Purpose:** Stress-test `begin declare variant` when base and variant overload sets differ in return type (`int` vs `float`) and when C/C++ overload mechanics differ.
- **Important symbols/config:** Four `RUN` modes cover C/C++ and `USE_FLOAT` on/off; macros choose `RETURN_TY` and expected values. Core AST artifacts are `OMPDeclareVariantAttr`, overloaded `also_before`/`also_after`, and `PseudoObjectExpr` only when variant dispatch is active.
- **Dependencies/integration:** Depends on OpenMP variant resolution, C `overloadable` attribute emulation, and C++ overload rules. Integration role is dispatch correctness at call sites and attribute attachment on base declarations.
- **Risks/study notes:** This file is the most semantically dense in the set. Study how FLOAT modes keep plain `CallExpr`s while INT modes introduce `PseudoObjectExpr` wrapping both base and selected variant call paths.

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-begin-declare-variant_1.c`
- **Purpose:** Verifies that inactive guarded variant regions can be skipped entirely, including regions containing unparsable text, while visible base functions still parse and dump correctly.
- **Important symbols/config:** Uses `match(device={kind(gpu)})` and a second `match(device={kind(fpga)})` block containing raw text `This text is never parsed!`; checks only base `also_before`, base `also_after`, and `test`.
- **Dependencies/integration:** Depends on OpenMP conditional parsing behavior for inactive variant scopes.
- **Risks/study notes:** Important parser-safety regression: inactive regions must not leak AST nodes or syntax errors. Good evidence that guarded variant scopes can suppress parsing, not just suppress selection.

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-begin-declare-variant_10.c`
- **Purpose:** Checks that variant specializations preserve or adapt function attributes/storage (`const`/`constexpr`, `static`, `nothrow`, `always_inline`) and that dispatch still selects variants.
- **Important symbols/config:** C and C++ differ via `CONST`; variant match is `implementation = {vendor(llvm)}`. Each base `also_beforeN` gets `OMPDeclareVariantAttr` referencing a variant `also_beforeN[implementation={vendor(llvm)}]`, and calls in `main` become `PseudoObjectExpr`s.
- **Dependencies/integration:** Depends on attribute propagation and OpenMP variant resolution. It also covers ABI-relevant flags like `static inline`, `nothrow`, and always-inline attrs in dumped declarations.
- **Risks/study notes:** Good comparison file for C vs C++ attribute spelling in AST. Watch how C uses explicit attr nodes (`ConstAttr`, `NoThrowAttr`), while C++ bakes some properties into function type/decl spelling.

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-begin-declare-variant_11.c`
- **Purpose:** Tests redeclaration/compatibility diagnostics when variants are declared before the base definition, especially for `constexpr` and `nothrow` mismatches in C++.
- **Important symbols/config:** `begin declare variant` comes first; later base definitions may trigger `cxx_mode-error` or `cxx17-warning`. AST checks focus on implicit base declarations carrying `OMPDeclareVariantAttr`, inherited attrs on later redecls, and `invalid` status on mismatched C++ declarations.
- **Dependencies/integration:** Combines OpenMP variant machinery with normal redeclaration rules and language-version-specific diagnostics.
- **Risks/study notes:** Critical for understanding that variant linkage affects ordinary redeclaration chains. In C mode the attrs can be inherited quietly; in C++ mode semantic incompatibilities surface while the inherited variant relation remains visible in the AST.

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-begin-declare-variant_12.c`
- **Purpose:** Verifies overload-set-aware variant selection when some overloads have variants and one (`float`) intentionally does not.
- **Important symbols/config:** C uses `__attribute__((overloadable))`; C++ relies on language overloading. Base overloads exist for `void`, `int`, `float`, `double`, `long`; variant block omits `float`. Calls in `main` therefore mix `PseudoObjectExpr`-based variant dispatch for covered overloads with a plain `CallExpr` for `float`.
- **Dependencies/integration:** Depends on overload resolution happening before or alongside variant mapping, and on per-overload `OMPDeclareVariantAttr`.
- **Risks/study notes:** This is the cleanest file for seeing partial coverage of an overload set. The missing `float` specialization is deliberate and should remain a direct base call.

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-begin-declare-variant_13.c`
- **Purpose:** Tests user-condition-based variant matching (`user={condition(1)}`) for both an existing base function and an implicitly declared base that is later defined.
- **Important symbols/config:** Base `also_before`, variant `also_after` plus variant `also_before`, later base `also_after`, and `test`. AST shows `OMPDeclareVariantAttr` on both bases and `PseudoObjectExpr` at call sites.
- **Dependencies/integration:** Depends on OpenMP user trait parsing and variant dispatch. The condition is constant-true, so selection is deterministic in the test.
- **Risks/study notes:** Useful for studying how condition traits are abbreviated in dump spelling (`condition(...)`). Also shows inherited variant attrs across later redeclarations of the base.

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-begin-declare-variant_2.c`
- **Purpose:** Covers coexistence of multiple variant traits on the same logical function family: `device={kind(cpu)}` plus vendor-scored implementation traits.
- **Important symbols/config:** Implicit base `also_before` accumulates two `OMPDeclareVariantAttr`s, one pointing to `also_before[device={kind(cpu)}]` and one to `also_before[implementation={vendor(llvm)}]`; `also_after` gets a scored llvm vendor variant.
- **Dependencies/integration:** Exercises OpenMP scoring syntax and multi-attribute attachment on one base declaration.
- **Risks/study notes:** Study attr ordering and call lowering: `also_after()` dispatches to the llvm-scored variant, while `also_before()` dispatches to the CPU-kind variant in this setup.

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-begin-declare-variant_3.c`
- **Purpose:** Same general scenario as `_2.c`, but with scores reversed so the llvm implementation variant becomes the preferred `also_before` specialization.
- **Important symbols/config:** `device={kind(cpu)}` variant returns `1`; `implementation={vendor(score(100):llvm)}` variant returns `0`. Base `also_before` carries both attrs; `test` should select the higher-priority implementation variant.
- **Dependencies/integration:** Depends on OpenMP trait scoring precedence, not just presence/absence of matches.
- **Risks/study notes:** Best paired with `_2.c` to study precedence rules. The AST shape stays similar while only callee binding expectations change.

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-begin-declare-variant_4.c`
- **Purpose:** Minimal CPU-kind variant test where only `also_before` has a variant and `also_after` remains ordinary.
- **Important symbols/config:** Base `also_before` is implicit with `OMPDeclareVariantAttr` pointing to `also_before[device={kind(cpu)}]`; `test` shows a plain `CallExpr` for `also_after` and `PseudoObjectExpr` for `also_before`.
- **Dependencies/integration:** Exercises one-sided variant dispatch within a small call graph.
- **Risks/study notes:** Good smallest example for learning how the AST differs between ordinary calls and variant-dispatched calls in the same return expression.

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-begin-declare-variant_5.c`
- **Purpose:** Verifies that variant dispatch still happens when functions are referenced through parenthesized names and address-of expressions used immediately as call targets.
- **Important symbols/config:** `main` calls `(also_after)()`, `(also_before)()`, `(&also_after)()`, `(&also_before)()`. AST shows `ParenExpr`, `UnaryOperator '&'`, and `PseudoObjectExpr` wrapping selected variant calls.
- **Dependencies/integration:** Depends on variant rewriting surviving syntactic wrappers around function designators.
- **Risks/study notes:** Useful for frontend lowering questions: the base spelling seen by the user remains in the primary call path, while the variant call is attached as the alternate semantic operation inside `PseudoObjectExpr`.

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-begin-declare-variant_6.c`
- **Purpose:** Ensures non-applicable variants are ignored entirely when traits do not match the current compiler (`vendor(ibm)` here).
- **Important symbols/config:** Variant block defines `also_after`/`also_before`, but the AST dump checks only base definitions and plain calls in `main`; there are no `OMPDeclareVariantAttr`-driven pseudo-object calls in the checked output.
- **Dependencies/integration:** Depends on applicability filtering before AST call rewriting.
- **Risks/study notes:** Important negative test: non-matching variants should not affect overload/callee selection or create visible dispatch scaffolding.

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-begin-declare-variant_7.c`
- **Purpose:** Confirms name visibility rules around variant-only declarations: variant-scope definitions should not make `not_OK` callable outside the variant region, while declared names remain valid.
- **Important symbols/config:** `OK_1` is predeclared, `OK_3` is postdeclared, `not_OK` exists only in the variant block. `test` intentionally errors on `not_OK()`; C gets an implicit-function-declaration style error, C++ gets unresolved lookup/recovery.
- **Dependencies/integration:** Combines OpenMP variant scoping with language-specific undeclared-function diagnostics.
- **Risks/study notes:** Good reminder that `begin declare variant` is not a namespace-export mechanism. The AST around the error also shows how Clang represents failed lookup differently in C vs C++.

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-begin-declare-variant_8.c`
- **Purpose:** Another score-ordering regression parallel to `_3.c`, checking that the selected `also_before` variant is the llvm implementation variant while `also_after` uses its score-0 llvm variant.
- **Important symbols/config:** Structure mirrors `_3.c`: CPU-kind variant for `also_before`, score-0 llvm variant for `also_after`, score-100 llvm variant for `also_before`. Calls in `test` become `PseudoObjectExpr`s for both names.
- **Dependencies/integration:** Same OpenMP trait-scoring and call-rewrite path as `_3.c`.
- **Risks/study notes:** Largely redundancy coverage; useful when auditing stability across similar score configurations.

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-begin-declare-variant_9.c`
- **Purpose:** Tests interaction between variant-enabled functions and function-pointer materialization, array storage, comma expressions, and indirect calls.
- **Important symbols/config:** `typedef int(*fd)(void);`, array `fns[2]`, assignments `&also_before` and `also_after`, then calls through `(foo(), also_after)()`, `(fns[0])()`, and `(1[fns])()`. Direct assignments capture base function pointers, while the comma-expression call uses direct function semantics.
- **Dependencies/integration:** Depends on distinguishing direct named calls from indirect pointer calls; variant dispatch should not rewrite arbitrary function-pointer invocations.
- **Risks/study notes:** Important semantic boundary test. Once a base function decays to a pointer and is stored, later indirect calls operate on that pointer, not on a re-selected variant.

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-begin-declare-variant_addr_1.c`
- **Purpose:** Similar to `_9.c`, but pushes function designators through another function parameter to confirm pointer-passing suppresses variant dispatch.
- **Important symbols/config:** Helper `test(int (*fd)(void)) { return fd(); }`; `main` passes `also_after`, `also_before`, and their addresses. AST shows only pointer decay / unary `&` into `test`, whose body performs a normal indirect `CallExpr` on `fd`.
- **Dependencies/integration:** Depends on call rewriting happening at direct-call formation time, not when a callee pointer originated from a variant-capable function.
- **Risks/study notes:** Good file to study if you need the precise boundary between direct semantic dispatch and plain C function-pointer behavior.

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-begin-declare-variant_decl_1.c`
- **Purpose:** Ensures that variant pragmas around declarations only do not affect call behavior, while still preserving the declaration chain in the AST.
- **Important symbols/config:** Contains only forward declarations inside `begin declare variant` blocks; comment notes current warning quality is weak. AST checks show simple `FunctionDecl` redecls with no variant-selected pseudo-object calls.
- **Dependencies/integration:** Depends on declaration handling rather than definition binding. It documents current behavior more than an intended optimization.
- **Risks/study notes:** Explicit `FIXME` says the warnings should improve because nothing is impacted. Treat this as current semantics coverage, not necessarily final design.

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-begin-declare-variant_namespace_1.cpp`
- **Purpose:** Verifies variant specialization matching in C++ namespace contexts, including mismatches caused by scope, `using namespace`, and ambiguous unqualified lookup.
- **Important symbols/config:** Namespaces `A`, `B`, `C`; variant region defines global `foo`, `B::foo`, `B::bar`, and `baz` under `using namespace C`. AST checks show only `B::bar` and `C::baz` attach `OMPDeclareVariantAttr` to their original declarations; `A::foo` remains unrelated. `implicit2` intentionally makes `foo()` ambiguous.
- **Dependencies/integration:** Depends on namespace lookup and OMP variant matching using the resolved target declaration, not just unqualified spelling.
- **Risks/study notes:** This is the key namespace-resolution test in the set. Study it to understand that variant matching is declaration-based and scope-sensitive, and that `using namespace` can make a specialization target `C::baz` without explicit qualification.

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-begin-declare-variant_nested.c`
- **Purpose:** Tests nested `begin declare variant` scopes and trait merging, plus `declare variant` equivalence for ISA traits.
- **Important symbols/config:** Three nested variant scopes combine `user={condition(1)}`, `device={kind(cpu)}`, `implementation={vendor(llvm, pgi), extension(match_any)}`, and `device={kind(any)}`, `implementation={dynamic_allocators}`; merged attrs appear flattened on base `also_before`/`also_after`. Later declarations `equivalent_isa_trait` and `non_equivalent_isa_trait` check how `isa("sse")` combines with `isa(sse)` vs `isa("sse2")`.
- **Dependencies/integration:** Depends on OpenMP trait normalization and merging logic in attribute construction, plus unevaluated decl-ref handling in `declare variant(test)`.
- **Risks/study notes:** High-value study file for trait-combination semantics. The merged dump spelling shows how nested scopes union traits rather than nesting attrs structurally.
