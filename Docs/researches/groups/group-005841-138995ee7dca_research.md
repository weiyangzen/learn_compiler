## `sources/llvm-project/clang/test/Modules/submodule-visibility.cpp`
- Purpose: regression test for submodule visibility, especially how `-fmodules-local-submodule-visibility`, `-fmodule-name`, explicit PCM loading, and textual inclusion affect name leakage and required includes.
- Important symbols/configuration: compile matrix is driven by `ALLOW_NAME_LEAKAGE`, `IMPORT`, and `ALLOW_TEXTUAL_NAME_LEAKAGE`; semantic probes are `n`, `m`, macros `A`/`B`, `b_template<int>()`, and `name_for_linkage`.
- Dependencies/integration: depends on `a.h`, `b.h`, and the `Inputs/submodule-visibility/module.modulemap`; also exercises driver forwarding through `%clang` and explicit module build/load via `%t/other.pcm`.
- Risks/study notes: this file is mostly about diagnostic correctness and visibility bookkeeping, including the subtle case where `-fmodule-name=x` causes textual inclusion but should still enforce submodule visibility rules.

## `sources/llvm-project/clang/test/Modules/submodules-merge-defs.cpp`
- Purpose: verifies that declarations imported indirectly stay unusable until the defining submodule becomes visible, and that later imports correctly merge definitions across submodules/modules.
- Important symbols/configuration: the pre-import block intentionally fails on `A`, `B::Inner2`, `C_Base`, `D::X`, `E`, `F`, `G`, `H`, `I`, `J`, `ScopedEnum`; modes are switched by `TEXTUAL`, `EARLY_INDIRECT_INCLUDE`, and `IMPORT_USE_2`.
- Dependencies/integration: pulls headers from `Inputs/submodules-merge-defs` such as `empty.h`, `indirect.h`, `merged-defs.h`, `import-and-redefine.h`, `use-defs.h`, and `use-defs-2.h`; tests both normal and local-submodule-visibility modes.
- Risks/study notes: this is a dense merge/visibility stress test; the ambiguous internal-linkage warnings around `StaticInline::g` and `G::g` highlight module ownership conflicts that are easy to regress.

## `sources/llvm-project/clang/test/Modules/submodules-preprocess.cpp`
- Purpose: checks that preprocessing-only module imports expose only the macros from imported submodules and diagnose misspelled or nonexistent submodules.
- Important symbols/configuration: `@import std.vector`, `@import std`, `@import std.hash_map`; macro probes are `HAVE_VECTOR`, `HAVE_TYPE_TRAITS`, and `HAVE_HASH_MAP`.
- Dependencies/integration: relies on `Inputs/submodules` module maps and headers; runs under `-Eonly` with Objective-C++ syntax because textual `@import` is used.
- Risks/study notes: useful for studying the preprocessor/module boundary, since it validates macro visibility independently of type lookup.

## `sources/llvm-project/clang/test/Modules/submodules.cpp`
- Purpose: semantic counterpart to the preprocess test, validating that imported submodules expose only their own declarations until broader imports occur.
- Important symbols/configuration: uses `vector`, `remove_reference`, and `hash_map` to check staged availability after `@import std.vector`, `@import std`, and `@import std.hash_map`.
- Dependencies/integration: depends on `Inputs/submodules` and implicit module maps; expected notes name hidden declarations from `type_traits.h` and `hash_map.h`.
- Risks/study notes: shows the distinction between importing a parent module and an optional/non-exported submodule: `std` still does not make `hash_map` available here.

## `sources/llvm-project/clang/test/Modules/suggest-include.cpp`
- Purpose: validates fix-it / diagnostic suggestions for missing includes when declarations are reachable only through textual or private headers in a moduleized include tree.
- Important symbols/configuration: probes `usetextual1/2`, `textual3/4/5`, and `private1/2/3`; comments distinguish when Clang should suggest `#include` versus when it must not.
- Dependencies/integration: imports the module by including `empty.h` from `Inputs/suggest-include`, then exercises notes originating from several textual/private headers.
- Risks/study notes: especially relevant for diagnostic UX; private header cases intentionally avoid exposing internal include paths even when a declaration exists in the imported module.

## `sources/llvm-project/clang/test/Modules/symlink-to-modular-header.c`
- Purpose: tests warnings for including a symlink that resolves to a modular header when the symlink path itself is not covered by a module map.
- Important symbols/configuration: uses `split-file`, creates `covered` and `uncovered` symlinks, enables `-Wmmap-deprecated-symlink-to-modular-header`, and also tests `-fmodules-lazy-load-module-maps` plus PCM-backed loading.
- Dependencies/integration: synthesizes `ModuleA`, `ModuleB`, `SymlinkA`, and a separate `pthread` extern-module scenario entirely inside the test body.
- Risks/study notes: this exercises filesystem identity versus module ownership, including the tricky path where a module is loaded from PCM before the symlinked include is seen.

## `sources/llvm-project/clang/test/Modules/tag-injection.c`
- Purpose: C-language test for tag visibility/injection across submodules, especially incomplete vs complete struct visibility.
- Important symbols/configuration: local header synthesis defines `struct a;` in one submodule and `struct b {}; void foo(struct b*);` in another; uses `f(struct a*)`, `g(struct b*)`, and an object definition `struct b b`.
- Dependencies/integration: builds module `X` with submodules `a` and `b` from a generated module map, then includes only `a.h`.
- Risks/study notes: comment notes a known limitation around C compatible-types merging; declaration use in function parameters can make a tag visible enough for lookup without making its definition usable for object definition.

## `sources/llvm-project/clang/test/Modules/tag-injection.cpp`
- Purpose: C++ analogue of tag injection behavior, checking that a declaration can become visible via use while the definition remains hidden.
- Important symbols/configuration: `using ::tm;`, virtual member declarations taking `struct X*`, override in `N::B`, and failing object definition `X x`.
- Dependencies/integration: generated module `X` has separate `a.h` (`struct tm;`) and `b.h` (`struct X {}; void foo(struct tm*);`); test runs both with and without local submodule visibility.
- Risks/study notes: good example of C++ name injection through type use in declarations; the visible declaration of `X` is insufficient for instantiation/storage.

## `sources/llvm-project/clang/test/Modules/template-default-args.cpp`
- Purpose: stress test for template default argument reachability across module boundaries, including redeclarations, forward declarations, aliases, and deferred lookup contexts.
- Important symbols/configuration: top-level templates `A` through `J`, plus later uses of `A<>`, `B<>`, `C<>`, `D<>`, `E<>`, `G<>`, `H<>`, `I<>`, `J<>`, `L<>`; `BEGIN`/`END` wrap the test inside or outside a namespace.
- Dependencies/integration: depends on `b.h`, `d.h`, `c.h`, and notes from `a.h` under `Inputs/template-default-args`; `DeferredLookup` exercises alias defaults during template instantiation.
- Risks/study notes: core risk is separating “template is known” from “default argument definition is reachable”; the warnings/errors document exactly where modules must preserve default-argument provenance.

## `sources/llvm-project/clang/test/Modules/template-function-specialization.cpp`
- Purpose: verifies what function templates and explicit specializations are preserved/exported through C++20 BMI emission, including reduced BMI mode.
- Important symbols/configuration: in `foo.cppm`, `foo`, `foo2`, `foo3`, and exported `foo4`; `foo2` is deliberately not exported, `foo3<int>` is declared but not defined in the interface, and `REDUCED` changes expected behavior for `foo2`.
- Dependencies/integration: self-contained split-file test using `emit-module-interface`, `emit-reduced-module-interface`, and `Use.cpp` with `import foo`.
- Risks/study notes: distinguishes between non-exported declarations being merely invisible versus optimized out entirely in reduced BMI; useful for understanding what survives serialization.

## `sources/llvm-project/clang/test/Modules/template-specialization-visibility.cpp`
- Purpose: confirms that both implicit and explicit template specializations remain usable after staged includes/imports.
- Important symbols/configuration: class template `S`, member class template `T<>::S`, and member enum template `T<>::E`; the test materializes `int` and `char` specializations and reads member `n` / enumerator `e`.
- Dependencies/integration: includes `c.h` first, then `a.h`, from `Inputs/template-specialization-visibility`; expected result is clean compilation.
- Risks/study notes: this is a positive visibility regression test; failures here usually indicate lost specialization records or incorrect delayed visibility when later headers are included.

## `sources/llvm-project/clang/test/Modules/template_default_argument.cpp`
- Purpose: C++20 modules test that exported templates can use default template arguments originating from non-exported global-module headers.
- Important symbols/configuration: `templ<T, U=T>`, `templ_func<T, U=void>()`, and exported `bar<G>()` which returns `templ<G>` and calls `templ_func<G>()`.
- Dependencies/integration: `B.cppm` includes `templ.h` in the global module fragment, exports module `B`, and `Use.cpp` imports `B` and calls `bar<int>()`.
- Risks/study notes: validates that serialized interface information retains enough default-argument data for downstream users even when the defining header itself is not re-included.

## `sources/llvm-project/clang/test/Modules/template_name_lookup.cpp`
- Purpose: verifies diagnostics for template name lookup and class template argument deduction through an imported C++20 module.
- Important symbols/configuration: `import foo;` then `X x;` is expected to fail with deduction-guide notes pointing into `foo.cppm`.
- Dependencies/integration: depends on `Inputs/template_name_lookup/foo.cppm` being compiled to `%t/foo.pcm` beforehand.
- Risks/study notes: primarily a diagnostic quality test; the important behavior is that imported deduction guides remain discoverable and are reported with accurate source locations.

## `sources/llvm-project/clang/test/Modules/textual-headers.cpp`
- Purpose: tests strict declaration-use enforcement for textual and private headers under modules.
- Important symbols/configuration: `-fmodules-strict-decluse`, `-fmodule-name=XG`, macros `GIMME_A_K`, `GIMME_AN_L`, `GIMME_AN_M`, and includes of `k.h`, `l.h`, `m2.h`, `m.h`.
- Dependencies/integration: relies on `Inputs/declare-use`; the final `const int g = k + l;` shows what remains usable despite earlier errors.
- Risks/study notes: distinguishes two failure classes: indirect module dependency violations (`l.h`, `m2.h`) and private-header access (`m.h`); useful for studying module dependency hygiene.

## `sources/llvm-project/clang/test/Modules/thread-safety.cpp`
- Purpose: regression test ensuring thread-safety analysis works correctly when lock annotations and helper APIs come from imported modules.
- Important symbols/configuration: `X::f()` manipulates `m.lock()`, `m.unlock()`, and `unlock(*this)` under `-Wthread-safety`.
- Dependencies/integration: includes `b.h` and `c.h` from `Inputs/thread-safety`; expected-no-diagnostics means imported annotations and modeled effects are preserved.
- Risks/study notes: if module deserialization drops capability/lock metadata, this kind of test starts emitting false positives.

## `sources/llvm-project/clang/test/Modules/timestamps.c`
- Purpose: checks whether PCM input-file records embed timestamps depending on `-fno-pch-timestamp`.
- Important symbols/configuration: builds the same module twice, dumps both PCMs with `llvm-bcanalyzer`, and matches `INPUT_FILES_BLOCK` records with `FileCheck` prefixes `TIMESTAMP` and `NOTIMESTAMP`.
- Dependencies/integration: includes `<c-header.h>` and requires `Inputs/module.modulemap`; also relies on stable analyzer output layout.
- Risks/study notes: ABI/tooling relevant because timestamp inclusion affects PCM reproducibility and cacheability; the final `not diff` asserts the dumps differ between modes.

## `sources/llvm-project/clang/test/Modules/type-aware-destroying-new-and-delete-modules.cpp`
- Purpose: codegen smoke test for type-aware destroying `new`/`delete` interactions across modules in C++26 mode.
- Important symbols/configuration: includes `type_aware_destroying_new_delete.h`, calls `in_module_tests()`, and allocates/deletes `A` through `E`; also runs on default and `i686-windows` triples.
- Dependencies/integration: depends on `Inputs/PR137102`; `-emit-llvm-only` means the test is validating successful semantic/codegen pipeline rather than diagnostics.
- Risks/study notes: interesting for ABI-sensitive destruction lookup, because type-aware delete selection can vary by target and must survive module serialization.

## `sources/llvm-project/clang/test/Modules/undefined-type-fixit1.cpp`
- Purpose: validates undefined-type diagnostics and visibility notes under `-fmodules-search-all`.
- Important symbols/configuration: `use_this1` should fail, while `use_this2` and `use_this2sub` succeed after including `public2.h` and `public2sub.h`; commented-out `public1.h` is intentionally omitted.
- Dependencies/integration: uses headers from `Inputs/undefined-type-fixit`; the expected note points to `public1.h`.
- Risks/study notes: this exercises the “search all modules for candidates” path while still respecting visibility, so it is mainly about accurate recovery suggestions rather than import semantics alone.

## `sources/llvm-project/clang/test/Modules/unnecessary-module-map-parsing.c`
- Purpose: ensures invalid module maps do not matter unless modules are actually enabled.
- Important symbols/configuration: first run with `-fmodules -fimplicit-module-maps` must fail with a module-map parse error; second run without modules must succeed while including `a1.h`.
- Dependencies/integration: depends on malformed content in `Inputs/unnecessary-module-map-parsing`.
- Risks/study notes: guards compile-mode separation; unnecessary module-map parsing would cause non-module builds to fail spuriously.

## `sources/llvm-project/clang/test/Modules/unused-global-init.cpp`
- Purpose: checks whether global initializers from modules are emitted based on actual module import/use, including transitive PCM imports.
- Important symbols/configuration: build steps create `init.pcm`, `unused.pcm`, and `used.pcm`; runtime probe is whether IR contains a call to `_ZN4InitC` under macros `INIT`, `OTHER`, `USED`, `UNUSED`.
- Dependencies/integration: uses `Inputs/unused-global-init` headers and explicit `-fmodule-file` loading; comments distinguish textual-include behavior from PCM behavior.
- Risks/study notes: directly ABI/codegen relevant because over-eager init emission changes startup behavior, while missing init emission breaks semantics.

## `sources/llvm-project/clang/test/Modules/update-after-load.cpp`
- Purpose: regression test that an already-loaded module can be updated with later namespace information without diagnostic fallout.
- Important symbols/configuration: includes `a.h`, declares `namespace llvm {}`, includes `b.h`, then defines `void llvm::f() {}`.
- Dependencies/integration: uses `Inputs/update-after-load`; success depends on lookup/redeclaration chains being updated after the namespace becomes known in the current TU.
- Risks/study notes: small file, but it targets a fragile sequencing issue in deserialized declarations.

## `sources/llvm-project/clang/test/Modules/update-exception-spec.cpp`
- Purpose: codegen/semantic smoke test for merging declarations involving exception specifications across headers/modules.
- Important symbols/configuration: includes `a.h`, forward-declares `use(B*)`, includes `c.h`, then defines `use(B*) { g(p); }`; compilation enables C++ exceptions and suppresses dynamic-exception-spec warnings.
- Dependencies/integration: relies on `Inputs/update-exception-spec`; `emit-llvm-only` means successful merged declaration state is the main criterion.
- Risks/study notes: exception-spec updates are a classic redeclaration-merging edge case, especially when parts arrive from modules.

## `sources/llvm-project/clang/test/Modules/use-after-free-2.c`
- Purpose: stress test for module-map/header ownership bookkeeping, likely around lifetime management, with many textual headers and chained PCM dependencies.
- Important symbols/configuration: synthetic module `A` owns `A.h` plus 46 textual headers, `B` includes `A.h`, and `C` includes all textual `Axx.h` files plus `B.h`; builds use `-fno-modules-prune-non-affecting-module-map-files`.
- Dependencies/integration: fully self-contained via `split-file`; `C.pcm` imports `B.pcm`, which imports `A.pcm`.
- Risks/study notes: no source-level semantic checks here; the value is in forcing Clang through a large deserialization graph that previously risked use-after-free or stale-file metadata issues.

## `sources/llvm-project/clang/test/Modules/using-decl-friend-2.cpp`
- Purpose: regression test for visibility of friend declarations referenced through `UsingShadowDecl` after redeclaration order changes across modules.
- Important symbols/configuration: module `A` defines `N::X`, module `B` defines `N::Friendly { friend class X; }`, module `C` imports both and does `using N::X;`; later `AlsoFriendly` adds another friend declaration before importing `C`, then `X *p;` must still work.
- Dependencies/integration: uses `#pragma clang module build/import` inline, so no external files are needed.
- Risks/study notes: comment identifies the bug source: the first declaration in the redecl chain becomes a friend declaration that is not ordinarily visible, but the using-shadow’s identifier namespace should still surface it.

## `sources/llvm-project/clang/test/Modules/using-decl-friend.cpp`
- Purpose: simpler friend/using-declaration regression test across sibling submodules.
- Important symbols/configuration: module `B.X` introduces `friend class X` inside `N::Friendly`; module `B.Y` contains the actual `N::X` declaration; importing `A` and `B.X`, then `using N::X;`, must make `X *p;` valid.
- Dependencies/integration: all module contents are embedded with `#pragma clang module`.
- Risks/study notes: demonstrates that friend-based name injection and later using-declarations must cooperate even when the canonical declaration lives in a different submodule.

## `sources/llvm-project/clang/test/Modules/using-decl-inheritance.cpp`
- Purpose: checks that a `using` declaration importing a base-class member remains valid across module boundaries.
- Important symbols/configuration: module `A` defines `struct A { virtual void Foo(double) const; }`; module `B` imports `A`, derives `struct B : A`, adds `using A::Foo`, and redeclares `Foo`; `main` calls `b.Foo(1.0)`.
- Dependencies/integration: runs with and without `-fmodules-local-submodule-visibility`, using inline module definitions.
- Risks/study notes: small positive test covering inheritance lookup plus deserialized using-decls.

## `sources/llvm-project/clang/test/Modules/using-decl-redecl.cpp`
- Purpose: tests redeclaration and typo-correction behavior for names introduced through using-declarations across modules.
- Important symbols/configuration: includes `d.h`, creates `namespace M { using ::n; }`, includes `c.h`, uses `N::clstring y = b;`, and triggers typo correction with `N::clstrinh s`.
- Dependencies/integration: relies on `Inputs/using-decl-redecl/module.modulemap` and headers in that directory; disables ambiguous internal linkage warnings.
- Risks/study notes: important angle is that typo-driven “import all declarations in N” still needs correct redecl chains and visibility for using-imported names.

## `sources/llvm-project/clang/test/Modules/using-decl.cpp`
- Purpose: comprehensive test of conflicting hidden using-declarations before and after importing additional modules.
- Important symbols/configuration: `EARLY_IMPORT` changes when `using_decl.a` is imported; local namespace `Y` plus global `using` declarations create potential conflicts, then `@import using_decl.b;` makes several uses ambiguous while leaving struct-type contexts valid.
- Dependencies/integration: depends on module imports `using_decl.a` and `using_decl.b` from `Inputs`; expected notes compare candidates in this file and `using-decl-b.h`.
- Risks/study notes: the mixed cases (`_mixed_1` through `_mixed_6`) are the key study aid because they separate value/function ambiguities from type-only names that remain usable.

## `sources/llvm-project/clang/test/Modules/using-directive-redecl.cpp`
- Purpose: regression test for repeated `using namespace` directives across submodules under local submodule visibility.
- Important symbols/configuration: module `M.TDFNodes` defines `Detail::TDF::TLoopManager` and `Internal::TDF` imports it via `using namespace`; module `M.TDFInterface` repeats the directive after importing `M.TDFNodes`; final TU imports `M.TDFNodes` and names `TLoopManager`.
- Dependencies/integration: inline modules only.
- Risks/study notes: confirms redeclaration merging of using-directives does not hide names or create duplicate-import issues.

## `sources/llvm-project/clang/test/Modules/using-directive.cpp`
- Purpose: validates how namespace `using` directives propagate visibility through imported modules and submodules.
- Important symbols/configuration: module `a.b` defines `b::n`, `a.c` imports `a.b` and does `namespace c { using namespace b; }`, and top-level module `a` imports `a.c` then does `using namespace c;`; `use1`, `use2`, and `use3` probe progressively broader imports.
- Dependencies/integration: uses inline `#pragma clang module` definitions and `-fmodules-local-submodule-visibility`.
- Risks/study notes: shows that importing a submodule does not retroactively inject names into unrelated scopes; only the parent module’s using-directive exposes `n` unqualified at global scope.

## `sources/llvm-project/clang/test/Modules/va_list.cpp`
- Purpose: smoke test for cross-module compatibility of `va_list`-related declarations/templates.
- Important symbols/configuration: imports modules `left` and `right`, then in variadic `g(int, ...)` calls `f<int>(k)`.
- Dependencies/integration: depends on `Inputs/va_list`; expected-no-diagnostics indicates the two imported modules agree on the variadic/type setup.
- Risks/study notes: likely guarding a platform-dependent type alias or builtin type unification issue involving `va_list`.

## `sources/llvm-project/clang/test/Modules/var-init-side-effects-modulemap.cpp`
- Purpose: module-map based regression around inline variable initialization side effects and inclusion order inside headers/modules.
- Important symbols/configuration: `Foo.h` defines `class foo` with static inline `foo::var`; `Bar.h` and `Baz.h` both reference `foo::var`, and `Baz.h` includes `Bar.h`; test TU just imports `Baz`.
- Dependencies/integration: synthetic module map defines separate modules `Foo`, `Bar`, and `Baz`.
- Risks/study notes: this checks that referencing an inline variable with a nontrivial initializer through multiple modular headers does not cause duplicate or misordered semantic work.

## `sources/llvm-project/clang/test/Modules/var-init-side-effects-templated.cpp`
- Purpose: C++20 module interface smoke test for constexpr/template value construction crossing the module boundary.
- Important symbols/configuration: exports `Wrapper<Float>`, `constexpr Wrapper<double> Compute()`, and templated `ComputeInFloat<Float>()` that converts from `Compute()` to `Wrapper<Float>`.
- Dependencies/integration: single-file module interface compiled directly with `-emit-module-interface`.
- Risks/study notes: focuses on templated value flow and initializer semantics in exported code rather than diagnostics; useful for checking module serialization of constexpr/template initialization paths.

## `sources/llvm-project/clang/test/Modules/var-init-side-effects.cpp`
- Purpose: tests cross-module use of an exported inline variable with initializer side effects in a two-module C++20 pipeline.
- Important symbols/configuration: `Foo.cppm` exports `class S` and inline variable `s = S{}`; `Bar.cppm` imports `Foo` and returns `s` from `bar()`.
- Dependencies/integration: explicit staged build of `Foo.pcm`, `Bar.pcm`, then object emission from the `Bar` PCM.
- Risks/study notes: ABI/codegen relevant because inline variable materialization and initialization must remain correct when consumed from another module and emitted from PCM.

## `sources/llvm-project/clang/test/Modules/var-templates.cpp`
- Purpose: verifies IR emission for a variable template instantiated across modules.
- Important symbols/configuration: module `A` defines `template<int> int n = 42;`, module `B` imports `A` and returns `n<0>` from `f()`, final TU imports `B` and calls `f()` from `g()`.
- Dependencies/integration: inline module definitions; `FileCheck` expects `@_Z1nILi0EE = linkonce_odr global i32 42, comdat`.
- Risks/study notes: important ABI point is linkage of variable template instantiations under modules; `linkonce_odr`/COMDAT must be preserved.

## `sources/llvm-project/clang/test/Modules/visibility-in-instantiation.cpp`
- Purpose: checks that hidden module imports can still participate in template instantiation and ADL inside an exported definition, while remaining unusable directly from outside.
- Important symbols/configuration: module `M.B` supplies `ST<T, U=void>`, module `M.C` supplies `foo(X<int>)`, module `N` defines `X<U>::f<T>()` calling both; downstream `g()` can call `X<int>().f<int>()` but not `ST<int>::f()` or `foo(X<int>())`.
- Dependencies/integration: uses inline module builds `M` and `N`.
- Risks/study notes: strong example of “definition-time visibility vs user-time visibility”; regressions here usually mean Clang loses lookup context during template instantiation.

## `sources/llvm-project/clang/test/Modules/visibility.cpp`
- Purpose: validates that PCM reuse is independent of the visibility mode used to build the module, and that TU visibility still controls emitted symbols.
- Important symbols/configuration: builds `foo` twice with `-fvisibility=default` and `hidden`, then compiles `test.cpp` in both modes against either PCM; functions `f1`, `f2`, `f3`, `f4`, and `test` drive the IR checks.
- Dependencies/integration: split-file defines `foo.h`, `test.cpp`, and `foo.modulemap`; requires `arm64e-apple-macos`.
- Risks/study notes: ABI-centric test; expected IR differentiates external, internal, and `linkonce_odr` visibility and proves the module file itself is shareable across TU visibility modes.

## `sources/llvm-project/clang/test/Modules/warn-unused-local-typedef.cpp`
- Purpose: ensures warnings produced while building a module are not re-emitted every time that module is imported from cache.
- Important symbols/configuration: runs the same import twice under `-Wunused-local-typedef`; first run must show `warning: unused typedef`, second run must not.
- Dependencies/integration: imports `warn_unused_local_typedef` from `Inputs`.
- Risks/study notes: this is about module build-vs-use diagnostics caching; repeated warnings on import would make module adoption noisy.

## `sources/llvm-project/clang/test/Modules/wildcard-submodule-exports.cpp`
- Purpose: tests wildcard submodule exports and which declarations become visible when importing particular submodules.
- Important symbols/configuration: after `@import C.One`, `A1` and `C1` are visible but `B1` is not; `@import C.Two` exposes `A2`, `B2`, `C2`; `@import B.One` exposes `B1`.
- Dependencies/integration: depends on `Inputs/wildcard-submodule-exports`.
- Risks/study notes: useful for understanding export graph behavior rather than textual inclusion; visibility is intentionally asymmetric across the imported submodules.

## `sources/llvm-project/clang/test/OpenMP/Inputs/declare-simd-fix.h`
- Purpose: small OpenMP input header defining declarations used in tests around `declare simd` fixups or propagation.
- Important symbols/configuration: guarded header with `#pragma omp declare simd` applied to `float foo(float,float,int);`; `bar` is a plain declaration without the pragma.
- Dependencies/integration: intended as a reusable include for OpenMP parser/semantic tests, not a standalone TU.
- Risks/study notes: the contrast between `foo` and `bar` is the point; tests using this file can compare attributed versus non-attributed declarations.

## `sources/llvm-project/clang/test/OpenMP/Inputs/declare_target_include.h`
- Purpose: minimal OpenMP input header for testing `declare target` regions across includes.
- Important symbols/configuration: wraps `void zyx();` in `#pragma omp begin declare target` / `end declare target`.
- Dependencies/integration: designed to be included by larger OpenMP tests that validate target-region propagation or device compilation metadata.
- Risks/study notes: intentionally tiny; any test using it is really checking pragma scoping and header inclusion behavior.

## `sources/llvm-project/clang/test/OpenMP/Inputs/multiple_regions.inc`
- Purpose: reusable OpenMP snippet representing a target region with a simple side effect.
- Important symbols/configuration: `#pragma omp target { i = i + VALUE; }` assumes surrounding test code provides `i` and macro `VALUE`.
- Dependencies/integration: meant for textual inclusion into other OpenMP tests to duplicate region structure without duplicating code.
- Risks/study notes: because it is an `.inc`, semantics depend entirely on the including file’s context; here the visible contract is only the target region and free identifiers.
