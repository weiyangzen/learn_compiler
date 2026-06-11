## `sources/llvm-project/clang/test/Modules/Inputs/submodules-merge-defs/defs.h`
Purpose: dense merge-stress header for Clang modules, covering classes, nested types, friends, typedef-tags, enums, templates, partial/explicit specializations, alias templates, and inline definitions. Key symbols: `A`, `B`, `D::X`, `F`, `H/I/J`, `MemberClassTemplate::A`, multiple namespaces. Dependencies: standalone. Role: canonical “same declarations seen through different submodules” input. Risks/study notes: several declarations are intentionally tricky or malformed-looking to test lookup, access checking, disambiguation, redecl merging, and specialization identity rather than runtime behavior.

## `sources/llvm-project/clang/test/Modules/Inputs/submodules-merge-defs/empty.h`
Purpose: empty header used to create/import a module with no declarations. Dependencies: none. Role: visibility and import-side-effect sentinel. Risk/study note: only meaningful through inclusion context.

## `sources/llvm-project/clang/test/Modules/Inputs/submodules-merge-defs/import-and-redefine.h`
Purpose: forces prior import via `empty.h`, then reparses `defs.h`. Dependencies: `empty.h`, `defs.h`. Role: reproduces “definition imported but not visible, then redefined textually” merge path. Risk: tests AST merge ordering, not API semantics.

## `sources/llvm-project/clang/test/Modules/Inputs/submodules-merge-defs/indirect.h`
Purpose: one-hop include wrapper. Dependency: `merged-defs.h`. Role: exercises indirect module ownership / merged definition visibility. Risk: behavior depends entirely on included header.

## `sources/llvm-project/clang/test/Modules/Inputs/submodules-merge-defs/merged-defs.h`
Purpose: direct wrapper around `defs.h`. Dependency: `defs.h`. Role: alternate header surface for the same declarations to trigger module merging. Risk: none beyond ownership/visibility.

## `sources/llvm-project/clang/test/Modules/Inputs/submodules-merge-defs/use-defs-2.h`
Purpose: second consumer header for `defs.h`. Dependency: `defs.h`. Role: ensures repeated use through distinct headers still maps to one merged definition set. Risk: no include guards by design.

## `sources/llvm-project/clang/test/Modules/Inputs/submodules-merge-defs/use-defs.h`
Purpose: first consumer header for `defs.h`. Dependency: `defs.h`. Role: counterpart to `use-defs-2.h` for duplicate import/reuse tests. Risk: no local declarations.

## `sources/llvm-project/clang/test/Modules/Inputs/submodules/hash_map.h`
Purpose: minimal mock container plus feature macro. Key symbols: `template<class Key, class Data> class hash_map`, `HAVE_HASH_MAP`. Role: submodule presence/probing input. Risk: intentionally skeletal API.

## `sources/llvm-project/clang/test/Modules/Inputs/submodules/import-self-a.h`
Purpose: defines `MyTypeA`. Role: base type visibility input for self-import tests. Risk: trivial typedef only.

## `sources/llvm-project/clang/test/Modules/Inputs/submodules/import-self-b.h`
Purpose: exercises `@import` of a sibling submodule during its own build and mixed visibility. Dependencies: `@import import_self.c`, `import-self-d.h`, visible `MyTypeA`, `MyTypeD`. Role: regression for self-import timing and visibility bugs. Risks/study notes: inline comments mark expected broken/odd behavior under test.

## `sources/llvm-project/clang/test/Modules/Inputs/submodules/import-self-c.h`
Purpose: defines `MyTypeC`. Role: intended import target in self-import test. Risk: trivial typedef.

## `sources/llvm-project/clang/test/Modules/Inputs/submodules/import-self-d.h`
Purpose: defines `MyTypeD`. Role: textual include fallback in self-import test. Risk: trivial typedef.

## `sources/llvm-project/clang/test/Modules/Inputs/submodules/not_missing.h`
Purpose: concrete available header with `NotMissingFunction`. Role: used by “missing header / availability” module tests as the include that should succeed when the top-level module is available. Risk: function definition in header is intentional.

## `sources/llvm-project/clang/test/Modules/Inputs/submodules/type_traits.h`
Purpose: tiny mock type-traits header. Key symbols: `remove_reference<T>`, partial specialization for `T&`, `HAVE_TYPE_TRAITS`. Role: input for submodule resolution and template visibility. Risk: minimal trait surface only.

## `sources/llvm-project/clang/test/Modules/Inputs/submodules/vector.h`
Purpose: tiny mock `vector` plus `HAVE_VECTOR`. Role: submodule feature/header lookup input. Risk: container has no operations.

## `sources/llvm-project/clang/test/Modules/Inputs/suggest-include/empty.h`
Purpose: empty sentinel header. Role: module/include suggestion baseline. Risk: only context-dependent.

## `sources/llvm-project/clang/test/Modules/Inputs/suggest-include/private1.h`
Purpose: declares `extern int private1;`. Role: private-header suggestion target. Risk: declaration only.

## `sources/llvm-project/clang/test/Modules/Inputs/suggest-include/private2.h`
Purpose: declares `extern int private2;`. Role: additional private-header target. Risk: declaration only.

## `sources/llvm-project/clang/test/Modules/Inputs/suggest-include/private3.h`
Purpose: declares `extern int private3;`. Role: private-header suggestion target used through wrapper includes. Risk: declaration only.

## `sources/llvm-project/clang/test/Modules/Inputs/suggest-include/textual1.h`
Purpose: defines macro `FOO(X)`. Role: textual-header suggestion input where declaration appears via macro expansion. Risk: no guard; macro context matters.

## `sources/llvm-project/clang/test/Modules/Inputs/suggest-include/textual2.h`
Purpose: expands `EXPAND_MACRO`. Role: tests suggest-include through caller-provided macro definitions. Risk: invalid alone by design.

## `sources/llvm-project/clang/test/Modules/Inputs/suggest-include/textual3.h`
Purpose: declares `extern int textual3;`. Role: textual header suggestion target. Risk: declaration only.

## `sources/llvm-project/clang/test/Modules/Inputs/suggest-include/textual4.h`
Purpose: declares `extern int textual4;`. Role: textual header suggestion target. Risk: declaration only.

## `sources/llvm-project/clang/test/Modules/Inputs/suggest-include/textual5.h`
Purpose: declares `extern int textual5;`. Role: textual header suggestion target. Risk: declaration only.

## `sources/llvm-project/clang/test/Modules/Inputs/suggest-include/useprivate1.h`
Purpose: wrapper include for `private1.h`. Role: tests when diagnostics suggest the wrapper versus the private leaf. Risk: no extra declarations.

## `sources/llvm-project/clang/test/Modules/Inputs/suggest-include/useprivate3.h`
Purpose: wrapper include for `private3.h`. Role: same as `useprivate1.h` for another header. Risk: no extra declarations.

## `sources/llvm-project/clang/test/Modules/Inputs/suggest-include/usetextual1.h`
Purpose: includes macro provider then uses it to declare `usetextual1`. Dependencies: `textual1.h`. Role: tests include suggestions for macro-generated declarations from textual headers. Risk: declaration shape depends on macro expansion.

## `sources/llvm-project/clang/test/Modules/Inputs/suggest-include/usetextual2.h`
Purpose: defines `EXPAND_MACRO` then includes `textual2.h` to emit `usetextual2`. Role: textual include suggestion via include-time macro expansion. Risk: only valid with the predefine present.

## `sources/llvm-project/clang/test/Modules/Inputs/suggest-include/usetextual3.h`
Purpose: wrapper include for `textual3.h`. Role: suggestion path input. Risk: none.

## `sources/llvm-project/clang/test/Modules/Inputs/suggest-include/usetextual4.h`
Purpose: wrapper include for `textual4.h`. Role: suggestion path input. Risk: none.

## `sources/llvm-project/clang/test/Modules/Inputs/suggest-include/usetextual5.h`
Purpose: wrapper include for `textual5.h`. Role: suggestion path input. Risk: none.

## `sources/llvm-project/clang/test/Modules/Inputs/system-out-of-date/X.h`
Purpose: system-style umbrella-ish header importing `Y.h`. Role: one branch in out-of-date system module tests. Risk: only import wiring.

## `sources/llvm-project/clang/test/Modules/Inputs/system-out-of-date/Y.h`
Purpose: empty leaf header. Role: shared dependency for system module freshness tests. Risk: none.

## `sources/llvm-project/clang/test/Modules/Inputs/system-out-of-date/Z.h`
Purpose: sibling to `X.h`, also importing `Y.h`. Role: alternate importer for stale-module checks. Risk: only import wiring.

## `sources/llvm-project/clang/test/Modules/Inputs/template-default-args/a.h`
Purpose: corpus for default template argument merging and deferred lookup. Key symbols: `A`..`L`, `FriendL`, `DeferredLookup::X/f/n/S`, indirect alias templates. Role: input for cross-header default-arg consistency tests. Risks: relies on external `BEGIN`/`END` markers and on deferred template instantiation behavior.

## `sources/llvm-project/clang/test/Modules/Inputs/template-default-args/b.h`
Purpose: intentionally empty companion header. Role: “no contribution” side of default-arg merge tests. Risk: none.

## `sources/llvm-project/clang/test/Modules/Inputs/template-default-args/c.h`
Purpose: second fragment defining defaults for `F` and `I`. Role: cross-header/default-arg merge input. Risk: depends on `BEGIN`/`END` harness markers.

## `sources/llvm-project/clang/test/Modules/Inputs/template-default-args/d.h`
Purpose: partial repeat of `L`, `FriendL`, and `DeferredLookup::Indirect` from `a.h`. Role: verifies identical defaults/friend declarations merge cleanly across module boundaries. Risk: duplication is intentional.

## `sources/llvm-project/clang/test/Modules/Inputs/template-nontrivial0.h`
Purpose: defines non-trivial class template `Class0<T>`, Objective-C-bearing `S0`, and factory `returnNonTrivial`. Role: baseline module for non-trivial template member ABI/import tests. Risk: uses `id`, so depends on ObjC type context.

## `sources/llvm-project/clang/test/Modules/Inputs/template-nontrivial1.h`
Purpose: imports `template_nontrivial0` and embeds `Class0<S0>` inside `S1`. Role: verifies imported non-trivial template specializations remain usable in later modules. Risk: constructor only declared.

## `sources/llvm-project/clang/test/Modules/Inputs/template-specialization-visibility/a.h`
Purpose: forward declares global `S<T>` and nested `T<U>::S`/`E`. Role: first half of specialization-visibility test. Risk: intentionally incomplete declarations.

## `sources/llvm-project/clang/test/Modules/Inputs/template-specialization-visibility/b.h`
Purpose: consumes declarations from `a.h` via `S<int>*`, `T<int>::S*`, `T<int>::E`. Role: checks visibility before definitions are imported. Risk: all uses are incomplete-type tolerant.

## `sources/llvm-project/clang/test/Modules/Inputs/template-specialization-visibility/c.h`
Purpose: defines `S<T>`, `T<U>::S`, and `T<U>::E`. Role: supplying definitions/specializations later in the module graph. Risk: depends on prior declarations from `a.h`.

## `sources/llvm-project/clang/test/Modules/Inputs/template-specialization-visibility/d.h`
Purpose: alternate top-level forward declarations of `S` and `T`. Role: explicit-instantiation side path. Risk: incomplete only.

## `sources/llvm-project/clang/test/Modules/Inputs/template-specialization-visibility/e.h`
Purpose: includes `c.h` and explicitly instantiates `S<char>` and `T<char>`. Role: forces template instantiation visibility / debug-info reachability. Risk: explicit instantiation depends on full definitions.

## `sources/llvm-project/clang/test/Modules/Inputs/templates-left.h`
Purpose: one side of a mirrored template-definition merge corpus. Key symbols: forward declarations, `List<bool>`, `N::Set`, `pendingInstantiationEmit`, `ExplicitInstantiation`, `DelayUpdates`, inline helpers, attributes/static member access. Dependency: `@import templates_top`. Role: tests merging of repeated declarations/definitions from different imports. Risks: many intentionally duplicated entities; meaning is in cross-file comparison.

## `sources/llvm-project/clang/test/Modules/Inputs/templates-right.h`
Purpose: right-side counterpart to `templates-left.h`, with slightly different declaration coverage (`Vector` definition, extra `defineListLongRight`). Dependency: `@import templates_top`. Role: second source of potentially mergeable template AST nodes. Risk: differences are deliberate to probe merge/update behavior.

## `sources/llvm-project/clang/test/Modules/Inputs/templates-top.h`
Purpose: shared template base layer. Key symbols: `Vector`, `List`, `Outer`, `ExplicitInstantiation`, `DelayUpdates`, `OutOfLineInline`, `EmitDefaultedSpecialMembers::*`, `WithUndefinedStaticDataMember`, `WithAttributes`. Role: imported foundation for left/right merge tests. Risks/study notes: includes non-trivial/trivial special-member patterns and attribute-bearing templates that matter to codegen and ODR checks.

## `sources/llvm-project/clang/test/Modules/Inputs/thread-safety/a.h`
Purpose: declares a lockable `mutex` with thread-safety attributes. Role: base annotation input. Risk: semantics are compiler-attribute driven only.

## `sources/llvm-project/clang/test/Modules/Inputs/thread-safety/b.h`
Purpose: defines `X` guarded by `mutex m` and `guarded_by(m)` field `n`. Dependency: `a.h`. Role: tests deserialization of thread-safety annotations on members. Risk: `f()` only declared.

## `sources/llvm-project/clang/test/Modules/Inputs/thread-safety/c.h`
Purpose: same `X` plus inline annotated `unlock(X&)`. Dependency: `a.h`. Role: adds function-level lock attribute to previous structure test. Risk: annotation correctness, not runtime logic, is the focus.

## `sources/llvm-project/clang/test/Modules/Inputs/typedef-tag-hidden.h`
Purpose: anonymous struct typedef `TypedefStructHidden_t`. Role: tests typedef-vs-tag visibility when the tag has no exposed name. Risk: type identity only.

## `sources/llvm-project/clang/test/Modules/Inputs/typedef-tag.h`
Purpose: same pattern for `TypedefStructVisible_t`. Role: visible counterpart in typedef-tag tests. Risk: type identity only.

## `sources/llvm-project/clang/test/Modules/Inputs/typo.h`
Purpose: imports `Empty` and declares minimal `NSString` interface. Role: typo-correction / module visibility input in Objective-C mode. Risk: intentionally incomplete Objective-C API.

## `sources/llvm-project/clang/test/Modules/Inputs/umbrella_header_order/umbrella/A.h`
Purpose: empty umbrella leaf. Role: header-order enumeration input. Risk: no content.

## `sources/llvm-project/clang/test/Modules/Inputs/umbrella_header_order/umbrella/B.h`
Purpose: empty umbrella leaf. Role: header-order enumeration input. Risk: no content.

## `sources/llvm-project/clang/test/Modules/Inputs/umbrella_header_order/umbrella/C.h`
Purpose: empty umbrella leaf. Role: header-order enumeration input. Risk: no content.

## `sources/llvm-project/clang/test/Modules/Inputs/umbrella_header_order/umbrella/D.h`
Purpose: empty umbrella leaf. Role: header-order enumeration input. Risk: no content.

## `sources/llvm-project/clang/test/Modules/Inputs/umbrella_header_order/umbrella/E.h`
Purpose: empty umbrella leaf. Role: header-order enumeration input. Risk: no content.

## `sources/llvm-project/clang/test/Modules/Inputs/umbrella_header_order/umbrella/F.h`
Purpose: empty umbrella leaf. Role: header-order enumeration input. Risk: no content.

## `sources/llvm-project/clang/test/Modules/Inputs/unavailable-local-visibility/a.h`
Purpose: guarded wrapper including `x.h`. Role: top-level local-visibility baseline. Risk: include guard state is part of the test.

## `sources/llvm-project/clang/test/Modules/Inputs/unavailable-local-visibility/b.h`
Purpose: includes `a.h`, asserts `A_H` and `X_H`, and declares `X f();`. Role: verifies local macro/header visibility survives unavailable-module handling. Risk: failures are preprocessor/visibility related.

## `sources/llvm-project/clang/test/Modules/Inputs/unavailable-local-visibility/x.h`
Purpose: guarded definition of `struct X`. Role: leaf dependency for local-visibility tests. Risk: none.

## `sources/llvm-project/clang/test/Modules/Inputs/undefined-type-fixit/public1.h`
Purpose: public struct `use_this1`. Role: candidate header for undefined-type fix-it suggestions. Risk: declaration only.

## `sources/llvm-project/clang/test/Modules/Inputs/undefined-type-fixit/public2.h`
Purpose: public struct `use_this2`. Role: candidate header for fix-it suggestions. Risk: declaration only.

## `sources/llvm-project/clang/test/Modules/Inputs/undefined-type-fixit/public2sub.h`
Purpose: public struct `use_this2sub`. Role: submodule/header variant for fix-it heuristics. Risk: declaration only.

## `sources/llvm-project/clang/test/Modules/Inputs/unnecessary-module-map-parsing/a1.h`
Purpose: defines `f()` inline in a header. Role: content-bearing header for module-map parsing minimization tests. Risk: header function definition is intentional.

## `sources/llvm-project/clang/test/Modules/Inputs/unused-global-init/init.h`
Purpose: declares global object `init` of type `Init` with ctor/dtor. Role: tracks whether importing a module forces unused global initialization. Risk: linker/runtime definitions absent by design.

## `sources/llvm-project/clang/test/Modules/Inputs/unused-global-init/other.h`
Purpose: empty peer header. Role: non-initializing control input. Risk: none.

## `sources/llvm-project/clang/test/Modules/Inputs/unused-global-init/unused.h`
Purpose: empty unused header. Role: control input for init-use analysis. Risk: none.

## `sources/llvm-project/clang/test/Modules/Inputs/unused-global-init/used.h`
Purpose: includes `init.h`. Role: “using this header brings in global init” case. Risk: behavior is side-effect visibility only.

## `sources/llvm-project/clang/test/Modules/Inputs/update-after-load/a.h`
Purpose: opens namespace `llvm`. Role: first half of namespace update-after-load test. Risk: empty namespace only.

## `sources/llvm-project/clang/test/Modules/Inputs/update-after-load/b.h`
Purpose: includes `a.h` then adds `llvm::f()`. Role: ensures namespace decl contexts update correctly after loading prior header. Risk: declaration only.

## `sources/llvm-project/clang/test/Modules/Inputs/update-exception-spec/a.h`
Purpose: declares `A::~A() throw(int)` and aggregate `B`. Role: baseline exception-spec source. Risk: old-style dynamic exception specs are intentional legacy coverage.

## `sources/llvm-project/clang/test/Modules/Inputs/update-exception-spec/b.h`
Purpose: repeats `A`/`B` and adds inline explicit destructor call `f(B*)`. Role: checks loaded exception spec updates into destructor lookup. Risk: duplication is deliberate.

## `sources/llvm-project/clang/test/Modules/Inputs/update-exception-spec/c.h`
Purpose: includes both prior headers and adds inline `g(B*)`. Role: forces combined view after multiple loads. Risk: depends on correct merge of repeated declarations.

## `sources/llvm-project/clang/test/Modules/Inputs/use-builtin.h`
Purpose: imports `builtin` and `builtin.sub`. Role: smoke test for built-in modules importability. Risk: no declarations locally.

## `sources/llvm-project/clang/test/Modules/Inputs/using-decl-a.h`
Purpose: defines globals and namespace-scope using declarations. Key symbols: `using_decl_type`, `using_decl_var`, `merged`, `UsingDecl::inner`. Role: baseline for using-declaration merge tests. Risk: mixed declarations/using chains are intentional.

## `sources/llvm-project/clang/test/Modules/Inputs/using-decl-b.h`
Purpose: extends `UsingDecl`, includes `using-decl-a.h`, and creates many global `using` declarations with potential hidden conflicts across functions, vars, and structs. Role: stress test for using-decl merging and hidden-name diagnostics. Risk: conflict patterns are deliberate, not reusable API.

## `sources/llvm-project/clang/test/Modules/Inputs/using-decl-redecl/a.h`
Purpose: defines `string`, constant `n`, and namespace `N` aliases/using declarations. Role: setup for re-export/redeclaration of `using`. Risk: simple but order-sensitive.

## `sources/llvm-project/clang/test/Modules/Inputs/using-decl-redecl/b.h`
Purpose: includes `a.h`, reuses `N::clstring`, and declares external `b`. Role: second stage in using-redecl chain. Risk: `extern` only.

## `sources/llvm-project/clang/test/Modules/Inputs/using-decl-redecl/c.h`
Purpose: includes `b.h` and repeats `using ::N::clstring;`. Role: checks repeat using-declaration merging. Risk: duplication intentional.

## `sources/llvm-project/clang/test/Modules/Inputs/using-decl-redecl/d.h`
Purpose: includes `a.h` only. Role: simpler alternate import path in same test family. Risk: none.

## `sources/llvm-project/clang/test/Modules/Inputs/va_list/left.h`
Purpose: imports `top`, defines variadic template `f` using `va_list` and `__builtin_va_start`. Role: left-half merge test for built-in varargs typedef deserialization. Risk: body intentionally minimal.

## `sources/llvm-project/clang/test/Modules/Inputs/va_list/right.h`
Purpose: identical counterpart to `left.h`. Role: right-half varargs merge test. Risk: duplication intentional.

## `sources/llvm-project/clang/test/Modules/Inputs/va_list/top.h`
Purpose: typedefs `__builtin_va_list` to `va_list`. Role: shared base module for vararg tests. Risk: compiler builtin dependency.

## `sources/llvm-project/clang/test/Modules/Inputs/va_list/va_list_a.h`
Purpose: declares `vprintf(..., va_list)`. Role: tests imported `va_list` usability across modules. Risk: declaration only.

## `sources/llvm-project/clang/test/Modules/Inputs/va_list/va_list_b.h`
Purpose: imports `va_list_a` and declares `NSLogv(id, va_list)`. Role: Objective-C-flavored follow-on varargs visibility case. Risk: depends on `id` existing in the compile environment.

## `sources/llvm-project/clang/test/Modules/Inputs/warn-unused-local-typedef.h`
Purpose: inline function with unused local typedef. Role: warning propagation / module diagnostics input. Risk: warning-only construct.

## `sources/llvm-project/clang/test/Modules/Inputs/warning-mismatch/Mismatch.h`
Purpose: defines `struct Mismatch`. Role: baseline header for warning-mismatch tests. Risk: trivial.

## `sources/llvm-project/clang/test/Modules/Inputs/warning-mismatch/System.h`
Purpose: imports `Mismatch.h` and defines `System`. Role: checks warning-state behavior across system headers/modules. Risk: trivial.

## `sources/llvm-project/clang/test/Modules/Inputs/warning.h`
Purpose: anonymous enum with value larger than signed `int`. Role: warning-generation input. Risk: constant range is intentional.

## `sources/llvm-project/clang/test/Modules/Inputs/weird_objc.h`
Purpose: hand-rolled `id` definition via `objc_object*`. Role: lightweight Objective-C type substrate for non-Apple tests. Risk: not full ObjC runtime ABI.

## `sources/llvm-project/clang/test/Modules/Inputs/wildcard-submodule-exports/A_one.h`
Purpose: declares `int *A1;`. Role: wildcard submodule export leaf. Risk: tentative-definition style global.

## `sources/llvm-project/clang/test/Modules/Inputs/wildcard-submodule-exports/A_two.h`
Purpose: declares `unsigned int *A2;`. Role: wildcard submodule export leaf. Risk: tentative-definition style global.

## `sources/llvm-project/clang/test/Modules/Inputs/wildcard-submodule-exports/B_one.h`
Purpose: declares `short *B1;`. Role: wildcard submodule export leaf. Risk: tentative-definition style global.

## `sources/llvm-project/clang/test/Modules/Inputs/wildcard-submodule-exports/B_two.h`
Purpose: declares `unsigned short *B2;`. Role: wildcard submodule export leaf. Risk: tentative-definition style global.

## `sources/llvm-project/clang/test/Modules/Inputs/wildcard-submodule-exports/C_one.h`
Purpose: imports `A.One` and `B.One`, then declares `long *C1;`. Role: consumer that should see wildcard-exported submodules transitively. Risk: import graph is the real subject.

## `sources/llvm-project/clang/test/Modules/Inputs/wildcard-submodule-exports/C_two.h`
Purpose: imports `A.Two` and `B.Two`, then declares `unsigned long *C2;`. Role: sibling wildcard-export consumer. Risk: import graph is the real subject.

## `sources/llvm-project/clang/test/Modules/Inputs/working-dir-test/Test.framework/Headers/Test.h`
Purpose: simple framework header declaring `test_me_call`. Role: framework search/working-directory resolution input. Risk: declaration only.

## `sources/llvm-project/clang/test/Modules/MixedModulePrecompile.cpp`
Purpose: end-to-end test mixing a C++20 PCH (`a.hpp`) with multiple module partitions and a final combined module `mod`. Key config: repeated `-include-pch`, `-emit-module-interface`, then object emission from `Mod.pcm`. Role: regression for interoperability between legacy PCH state and C++20 named modules. Risks/study notes: all module units are intentionally tiny; the important part is the build choreography and whether the shared PCH state remains valid across all PCM loads.

## `sources/llvm-project/clang/test/Modules/ModuleDebugInfo.cpp`
Purpose: compares debug-info emission between Objective-C++ modules and a C++ PCH using `DebugCXX`. Key config: `-debug-info-kind=limited`, `-dwarf-version=5`, `-fmodule-format=obj`, many `FileCheck` patterns on DI nodes. Role: large regression corpus for module debug metadata stability, especially templates, typedefs, anonymous types, and imported entities. Risks/study notes: value is in the expected DWARF/LLVM IR shape, not runtime code.

## `sources/llvm-project/clang/test/Modules/ModuleDebugInfoDwoId.cpp`
Purpose: checks module DWO IDs match the main file’s DWO ID under `-dwarf-ext-refs`. Key symbol: imported `DebugDwoId`, object `Dummy d`. Role: debug-info consistency regression across PCM/main TU boundaries. Risk: verifies exact emitted IDs, so it is sensitive to container metadata generation.

## `sources/llvm-project/clang/test/Modules/ModuleModuleDebugInfo.cpp`
Purpose: verifies standalone debug info for a type (`AF`) reachable through nested module imports from `DebugNestedB.h`. Role: ensures types not directly anchored in the importing TU still get proper DI nodes. Risk: only debug metadata matters.

## `sources/llvm-project/clang/test/Modules/Reachability-Private.cpp`
Purpose: C++20 module test for private module fragment reachability. Key symbols: exported incomplete `X`, `g`, `factory`, private definition of `X`, inline/static functions. Role: verifies importers cannot use private definitions, and unreached inline definitions are diagnosed. Risks/study notes: expected diagnostics are central; reduced BMI and full BMI must agree.

## `sources/llvm-project/clang/test/Modules/Reachability-func-default-arg.cpp`
Purpose: tests that a non-exported type `t` used only in an exported function’s default argument remains sufficiently reachable for `foo()`. Role: reachability regression for default-argument materialization. Risk: subtle because `t` itself is not exported.

## `sources/llvm-project/clang/test/Modules/Reachability-func-ret.cpp`
Purpose: analogous test for a hidden return type `t` in exported `foo()`. Role: ensures callers can use the function even when the concrete return type is not named explicitly. Risk: depends on “reachable through interface” rules, not name visibility.

## `sources/llvm-project/clang/test/Modules/Reachability-template-default-arg.cpp`
Purpose: tests reachability through template default arguments: `A<>` should work, explicit `A<t>` should fail because `t` is not visible. Role: distinguishes reachability from ordinary lookup. Risk: good study case for exported template interfaces.

## `sources/llvm-project/clang/test/Modules/Reachability-template-instantiation.cpp`
Purpose: checks that module interface `Use` can mix header-defined `Wrapper<T>` with imported module-defined `Wrapper2<T>` across interface and implementation units. Role: regression for template instantiation reachability across named modules and header includes. Risk: split-file layout matters more than code complexity.

## `sources/llvm-project/clang/test/Modules/Reachability-using-templates.cpp`
Purpose: verifies an exported alias template `u = t<T>` remains usable even when underlying `t` is not exported by name. Role: reachability through alias templates. Risk: minimal surface, pure name-lookup semantics.

## `sources/llvm-project/clang/test/Modules/Reachability-using.cpp`
Purpose: same reachability check for non-template `using u = t;`. Role: ensures alias exports make the underlying type constructible to importers. Risk: minimal.

## `sources/llvm-project/clang/test/Modules/Wsystem-headers-in-module.c`
Purpose: ensures `-Wsystem-headers-in-module=sys_mod` reports warnings only from the named system module, not other system modules/headers. Key config: system module map with `sys_mod`, `other_sys_mod`, `dependent_sys_mod`. Role: diagnostic filtering regression. Risk: exact warning routing is the focus.

## `sources/llvm-project/clang/test/Modules/adl.cpp`
Purpose: tests argument-dependent lookup across imported modules when one module re-exports a `using N::f;`. Key symbols: module `a.x` defines `N::f`, module `a.y` imports and re-exports via `using`. Role: verifies ADL and ordinary lookup behavior differ correctly between direct and indirect imports. Risk: `ONLY_Y` branch changes expected diagnostics.

## `sources/llvm-project/clang/test/Modules/align-val-t-merge.cpp`
Purpose: regression for merging implicitly created `std::align_val_t` with an explicit module definition after virtual-dtor-triggered `DeclareGlobalNewDelete`. Role: fixes type mismatch in `__builtin_operator_delete` when module and implicit declarations diverge. Risks/study notes: strong AST merge / deserialization bug reproducer; actual logic is just enough to force operator delete resolution.

## `sources/llvm-project/clang/test/Modules/anon-namespace.cpp`
Purpose: smoke test that importing modules involving anonymous namespaces compiles cleanly. Dependencies: `b1.h`, `c.h`, `using namespace N;`. Role: regression for anonymous-namespace handling in modules. Risk: all interesting behavior is in unseen inputs.

## `sources/llvm-project/clang/test/Modules/anon-redecl.cpp`
Purpose: verifies anonymous-record redeclarations merge correctly across modules under local submodule visibility. Dependencies: `a.h`, `b.h`, `c1.h`, `c2.h`. Role: regression for anonymous type identity. Risk: content lives in inputs; this TU only triggers use sites.

## `sources/llvm-project/clang/test/Modules/asm-goto.c`
Purpose: checks LLVM IR/codegen for a module-imported function using `asm goto`/`callbr`. Dependency: `a.h` from `Inputs/asm-goto`. Role: ensures module deserialization preserves the special control-flow builtin form. Risk: IR shape is the target, not semantics.

## `sources/llvm-project/clang/test/Modules/auto-import-unavailable.cpp`
Purpose: validates behavior when implicit module import is blocked by missing headers or unsatisfied `requires`. Key configs: `MISSING_HEADER`, `NONREQUIRED_MISSING_HEADER`, `MISSING_REQUIREMENT`. Role: availability/error-path regression. Risk: comments document exact expected build/no-build behavior.

## `sources/llvm-project/clang/test/Modules/autoload-subdirectory.cpp`
Purpose: checks module autoload when headers live in subdirectories and are included/imported with different syntax. Dependencies: `a.h`, `c.h`. Role: header search / autoload regression. Risk: interesting declarations are in inputs.

## `sources/llvm-project/clang/test/Modules/available-is-better.cpp`
Purpose: ensures an available module is preferred and built even when alternates may exist. Dependency: `available-is-better.h`. Role: module selection heuristic regression. Risk: only build remark is checked.

## `sources/llvm-project/clang/test/Modules/bounds-safety-attributed-type.c`
Purpose: verifies deserialization of attributed array type `__attribute__((counted_by(count)))` from a built module. Key symbol: imported `struct Test`. Role: AST import regression for bounds-safety type sugar and field references. Risk: AST dump checks exact attributed type printing.

## `sources/llvm-project/clang/test/Modules/build-session-validation-relocated-modules.c`
Purpose: tests relocation checks under `-fmodules-validate-once-per-build-session` when frameworks move between search paths. Key config: session timestamp, preferred/fallback framework dirs, `-Rmodule-validation`. Role: module cache validation and relocation detection regression. Risks/study notes: timestamp ordering is essential; relocation should only be checked in the “newer session” case.

## `sources/llvm-project/clang/test/Modules/builtin-vararg.c`
Purpose: regression for builtin vararg types during module/PCH deserialization ordering. Key pieces: custom `stdarg.h`, overloaded `implementation_of_builtin`, macro `acos`, PCH + explicit PCM. Role: ensures `__builtin_va_list` is available when preloaded decls need mangling during `InitializeSema`. Risk: deliberately constructed fragile load order.

## `sources/llvm-project/clang/test/Modules/check-for-sanitizer-feature.cpp`
Purpose: tests which sanitizer flags affect module hashing/rebuilds and PCH compatibility. Key configs: `-fsanitize=address` versus benign UBSan/CFI flags, `__has_feature(address_sanitizer)`, `HAS_ASAN`. Role: module-context hash correctness regression. Risk: distinguishes AST-affecting sanitizer features from codegen-only ones.

## `sources/llvm-project/clang/test/Modules/clang-pragmas.c`
Purpose: exercises `#pragma clang __debug module_map/module_lookup`. Role: diagnostics/inspection regression for module map discovery. Risk: warnings are expected before lookup causes header search.

## `sources/llvm-project/clang/test/Modules/codegen-extern-template.cpp`
Purpose: codegen regression for explicit instantiation overriding an `extern template` declaration imported from a module header. Dependency: `codegen-extern-template.h`. Role: ensures emitted IR contains a real weak definition for `foo<int>`. Risk: focused on symbol emission.

## `sources/llvm-project/clang/test/Modules/codegen-extern-template.h`
Purpose: template header declaring `foo`, `extern template int foo<int>();`, and inline `bar()`. Role: reproducer substrate for codegen/import behavior around extern templates. Risk: small but ABI-relevant.

## `sources/llvm-project/clang/test/Modules/codegen-visibility.cpp`
Purpose: verifies explicit modules built under default visibility can be consumed under hidden visibility without wrong linkage. Key symbols: `f1`..`f4`; checks IR for `declare`, `internal`, `weak_odr`. Role: codegen/linkage regression across module visibility modes. Risk: target-specific (`arm64e`) and IR-shape sensitive.

## `sources/llvm-project/clang/test/Modules/compare-file-size.py`
Purpose: tiny utility returning whether `file1` is smaller than `file2`. Dependencies: `argparse`, `os.path.getsize`. Role: helper script for tests that compare artifact sizes. Risk: return code behavior depends on Python truthy exit handling; there is no printed output.

## `sources/llvm-project/clang/test/Modules/compare-record.c`
Purpose: exhaustive record-layout/definition mismatch regression across modules. Key content: generated `first.h`/`second.h`, many structs/unions testing field presence, names, order, types, bitfields, arrays, nested/anonymous records. Role: validates Clang’s “different definitions in different modules” diagnostics and note quality. Risks/study notes: huge expected-diagnostic corpus; the generated headers are the real substance.

## `sources/llvm-project/clang/test/Modules/compiler_builtins_x86.c`
Purpose: smoke test importing x86 compiler builtin headers as modules under freestanding modes and multiple targets/options. Dependency: `<x86intrin.h>`. Role: builtin-header modularization regression. Risk: architecture and driver config sensitive.

## `sources/llvm-project/clang/test/Modules/concept_differ.cpp`
Purpose: checks ambiguity when two modules define same concept name `A` with different bodies. Role: concept name lookup and module merge regression. Risk: ambiguity is expected; semantics of the concepts themselves are irrelevant.

## `sources/llvm-project/clang/test/Modules/concept_serialization.cpp`
Purpose: ensures concepts and subsumption checks deserialize correctly from modules without assertions. Key symbols: `common_reference_with`, `input_iterator`, partial specialization of `iter_value_or_void`. Role: concept AST serialization regression. Risk: compile-only, no diagnostics expected.

## `sources/llvm-project/clang/test/Modules/config-mismatch.cpp`
Purpose: tests redundant include of a module-owned header inside a namespace when config mismatches/warnings are suppressed. Dependencies: generated `foo.h`, module `M`. Role: regression for include-to-import behavior and namespace containment diagnostics. Risk: `bar.h` deletion in RUN lines stresses robustness to stale module map state.

## `sources/llvm-project/clang/test/Modules/const-var-init-update.cpp`
Purpose: verifies constexpr static data member use remains correct after cross-module updates. Key symbols: `numeric_limits<T>::__max/max`, `module_b::a`, local `b`. Role: constant-evaluation/AST update regression. Risk: requires correct merge of instantiated constexpr members.

## `sources/llvm-project/clang/test/Modules/constexpr-initialization-failure.cpp`
Purpose: regression for importing a header unit that defines a constexpr object of a union-containing type, then declaring another constexpr object in the main TU. Role: ensures module import does not break constexpr initialization / layout assumptions. Risks: split-file harness and header-unit flow are essential.

## `sources/llvm-project/clang/test/Modules/context-hash.c`
Purpose: checks which options contribute to module context hash, especially search paths, diagnostics, Objective-C runtime, and comment commands. Dependency: `<stdio.h>`. Role: module cache key correctness regression. Risk: exact `Rmodule-build` output and hash reuse behavior are the substance.

## `sources/llvm-project/clang/test/Modules/crash-typo-correction-visibility.cpp`
Purpose: crash regression for typo correction with hidden module members. Key symbols: `S::member`, overload `f(...)`, erroneous `f(member)`. Role: ensures undeclared-name handling remains stable with module visibility restrictions. Risk: only diagnostic path matters.

## `sources/llvm-project/clang/test/Modules/cxx-decls.cpp`
Purpose: broad C++ declaration merging smoke test across several imported modules. Key behaviors: implicit/global new/delete reuse, friend access, non-trivial constructors, merged globals, name-for-linkage, overrides, extern "C", namespace aliasing, inherited constructors. Role: regression for many declaration kinds after module import. Risk: most semantics live in unseen inputs; this TU mainly asserts they compose.

## `sources/llvm-project/clang/test/Modules/cxx-dtor.cpp`
Purpose: emit LLVM for imported destructor-heavy C++ module inputs on Itanium and Windows targets. Dependency: `b.h` from `Inputs/cxx-dtor`. Role: codegen stability regression for destructors across ABIs. Risk: target-sensitive, no local assertions.

## `sources/llvm-project/clang/test/Modules/cxx-inline-namespace.cpp`
Purpose: tests visibility of names from inline namespaces across modules. Key symbols: failing `T`, valid `X::Elaborated*`. Role: lookup/visibility regression. Risk: declarations reside in imported inputs.

## `sources/llvm-project/clang/test/Modules/cxx-irgen.cpp`
Purpose: large IR-generation regression using imported module templates/classes. Key checks: inline method emission, available_externally/alwaysinline functions, implicit special members, operator delete lookup, template calls. Role: validates IRGen after deserializing rich C++ AST from modules. Risk: highly target/IR-shape specific.

## `sources/llvm-project/clang/test/Modules/cxx-linkage-cache.cpp`
Purpose: tests caching of C++ linkage names and visibility after module import. Key symbols: unknown `T`, `D::U<int>`, `f(u)`. Role: regression for stale/hidden linkage info. Risk: declarations live in imported input.

## `sources/llvm-project/clang/test/Modules/cxx-lookup.cpp`
Purpose: ensures namespace `llvm` and namespace `N` entities from headers/modules look up correctly after prior declarations. Dependencies: `c2.h`, `na.h`, `nb.h`. Role: lookup/update-after-load regression. Risk: inputs contain the interesting merge cases.

## `sources/llvm-project/clang/test/Modules/cxx-many-overloads.cpp`
Purpose: smoke test that importing a module with many overloads still resolves `f(N::X<0>())` correctly. Role: overload-set deserialization regression. Risk: compile-only.

## `sources/llvm-project/clang/test/Modules/cxx-templates.cpp`
Purpose: comprehensive module-template regression spanning overload sets, template-parameter kinds, delayed lookup, hidden specializations, merged enums, partial/explicit specializations, implicit special members, alias templates, friend templates, and AST dump checks. Role: one of the core C++ templates/module stress tests. Risks/study notes: many failures are intentionally expected; read comments as a map of module visibility and instantiation rules.

## `sources/llvm-project/clang/test/Modules/cxx17-exception-spec.cpp`
Purpose: regression for C++17 `noexcept` evaluation when imported declarations and pending function bodies are deserialized together. Key symbols: `return_true`, `X::f`, alias `T`. Role: avoids failed exception-spec evaluation during load. Risk: subtle sequencing bug reproducer.

## `sources/llvm-project/clang/test/Modules/cxx17-inline-variables.cpp`
Purpose: checks inline variable / constexpr class template member usage across modules in C++17. Key symbol: `ak<bool, true>::value`. Role: regression for inline variable definition visibility after imports. Risk: minimal code, semantics in module build.

## `sources/llvm-project/clang/test/Modules/cxx17.cpp`
Purpose: C++17 module smoke/regression test for merged exception specs and class template deduction guides. Dependencies: `decls.h`. Role: ensures C++17-only language features survive module import. Risk: compile-only.

## `sources/llvm-project/clang/test/Modules/cxx20-10-1-ex1.cpp`
Purpose: standard-example-based test for module partitions and implementation units (`A`, `A:Foo`, `A:Internals`). Role: verifies build order, partition imports, and implementation use under full and reduced BMI. Risk/study note: split-file layout mirrors standard text; the graph matters more than code.

## `sources/llvm-project/clang/test/Modules/cxx20-10-1-ex2.cpp`
Purpose: standard example showing which units implicitly import primary module `B` and when partition-to-partition imports propagate non-exported imports. Role: diagnostic and visibility regression for interface/implementation/partition relationships. Risk: comments cite standard rule; good study case for `[module.import]p7`.

## `sources/llvm-project/clang/test/Modules/cxx20-10-2-ex1.cpp`
Purpose: standard-based diagnostics for illegal exports: export in GMF header, anonymous namespaces, internal-linkage entities. Role: parser/semantic enforcement of exported-declaration rules. Risk: intentionally diagnostic-heavy.

## `sources/llvm-project/clang/test/Modules/cxx20-10-2-ex2.cpp`
Purpose: standard-based test for exported `using` declarations pulling in names from headers, header units, and modules, while rejecting module-linkage or internal-linkage targets. Role: export legality regression. Risk: header-unit import warning is expected.

## `sources/llvm-project/clang/test/Modules/cxx20-10-2-ex3.cpp`
Purpose: confirms `export using T = S;` is valid even when `S` itself is only forward-declared. Role: alias-export reachability rule regression. Risk: tiny compile-only case.

## `sources/llvm-project/clang/test/Modules/cxx20-10-2-ex4.cpp`
Purpose: checks that exporting a typedef alias of `S` is fine, but exporting a later redeclaration of `S` itself is not when the prior declaration had module linkage. Role: export/redeclaration legality regression. Risk: relies on subtle distinction between alias export and entity export.

## `sources/llvm-project/clang/test/Modules/cxx20-10-2-ex5.cpp`
Purpose: standard-based reachability test for exported members, lambdas, incomplete `A`, internal-linkage parameter type `S`, and exported constant `n`. Role: importer should see exported complete members but not later private definitions. Risk: split implementation unit defines `A`; importer must still treat it incomplete.

## `sources/llvm-project/clang/test/Modules/cxx20-10-2-ex6.cpp`
Purpose: rejects exporting redeclarations whose earlier declarations have internal or module linkage. Key cases: `f`, `S`, `N::x`. Role: enforcement regression for export-linkage rules. Risk: diagnostics only.

## `sources/llvm-project/clang/test/Modules/cxx20-10-2-ex7.cpp`
Purpose: confirms exported namespace members and static assertions are fine after DR P2615R1. Role: positive counterpart to previous export-diagnostic tests. Risk: tiny compile-only case.

## `sources/llvm-project/clang/test/Modules/cxx20-10-3-ex1.cpp`
Purpose: standard-based check that implementation partitions cannot be exported. Role: partition classification and diagnostics regression. Risk: warning plus error expected for `export import :PartImpl`.

## `sources/llvm-project/clang/test/Modules/cxx20-10-3-ex2.cpp`
Purpose: verifies a module cannot import itself in either implementation or interface unit. Role: self-import diagnostics regression. Risk: tiny but important parser/semantic check.

## `sources/llvm-project/clang/test/Modules/cxx20-10-5-ex1.cpp`
Purpose: private module fragment example checking inline declarations must be defined before the private fragment and private type definitions stay unreachable to importers. Role: standards-based regression for private fragments. Risk: diagnostics intentionally differ for good/bad inline cases.

## `sources/llvm-project/clang/test/Modules/cxx20-disable.cpp`
Purpose: confirms C++20 module syntax is rejected under `-fno-cxx-modules`. Role: feature-toggle regression. Risk: expected diagnostics are parser fallback messages, not polished module-specific text.

## `sources/llvm-project/clang/test/Modules/cxx20-export-import.cpp`
Purpose: ensures `export import` is rejected in a normal source file outside a module interface. Role: syntax/semantic gating regression. Risk: minimal.

## `sources/llvm-project/clang/test/Modules/cxx20-fatal-module-loader-error.cpp`
Purpose: checks fatal handling of an invalid `.pcm` while AST dump still continues far enough to show local decl `n`. Role: robustness and diagnostic quality regression for module loader failures. Risk: loader should fail on zero-byte `A.pcm`.

## `sources/llvm-project/clang/test/Modules/cxx20-hu-01.cpp`
Purpose: end-to-end header-unit generation/import test, including nested exported header-unit imports and `-module-file-info` output. Role: validates primary-module indexing, import remarks, and reuse inside named modules. Risk: experimental header-unit warnings are expected.

## `sources/llvm-project/clang/test/Modules/cxx20-hu-02.cpp`
Purpose: similar to HU-01 but distinguishes user-header, system-header, and absolute-path header units. Role: tests naming/path canonicalization in header-unit metadata and import remarks. Risk: search path kind affects module identity.

## `sources/llvm-project/clang/test/Modules/cxx20-hu-03.cpp`
Purpose: verifies `#pragma once` works when processing headers as C++20 header units, including a header unit importing another header unit. Role: include-once semantics regression. Risk: relies on correct duplicate suppression across direct and indirect imports.

## `sources/llvm-project/clang/test/Modules/cxx20-hu-04.cpp`
Purpose: tests macro preservation and conditional compilation across header units and re-exported header units. Key macros: `FORTYTWO`, `__GUARD`, `KAP`, `FOO_BRANCH`/`BAR_BRANCH`. Role: macro-state serialization regression. Risk/study notes: important distinction between exported/imported macros and undefined macros that must stay hidden.

## `sources/llvm-project/clang/test/Modules/cxx20-hu-05.cpp`
Purpose: checks a header unit built from preprocessed `.iih` output is still named after the original header. Role: header-unit source-identity regression. Risk: preprocess-to-HU pipeline only.

## `sources/llvm-project/clang/test/Modules/cxx20-hu-06.cpp`
Purpose: verifies `-E -fdirectives-only` output can still produce a correct header unit with preserved macros, including builtin `__cplusplus`. Role: directives-only preprocessing compatibility regression. Risk: relies on macro preservation from builtin context too.

## `sources/llvm-project/clang/test/Modules/cxx20-hu-bad-input.cpp`
Purpose: rejects multiple inputs when emitting a single header unit. Role: driver/frontend validation regression. Risk: simple error-path test.

## `sources/llvm-project/clang/test/Modules/cxx20-import-diagnostics-a.cpp`
Purpose: large diagnostic suite for import placement/order rules in C++20 module/interface/implementation units. Role: enforces “imports immediately follow module declaration” and no self-imports, while permitting imports in the global module fragment. Risk: split examples intentionally mix valid and invalid orderings.

## `sources/llvm-project/clang/test/Modules/cxx20-import-diagnostics-b.cpp`
Purpose: more diagnostics around imports in GMF/private fragments and partition imports outside module purview. Role: semantic enforcement of where named-module and partition imports may appear. Risk: several cases are standard-corner-case checks.

## `sources/llvm-project/clang/test/Modules/cxx20-include-translation.cpp`
Purpose: tests include-translation of `#include` into header-unit imports only in allowed regions. Key symbols/macros: `ONE`..`FIVE`, functions `foo/bar/baz/boo/five`. Role: regression for `-Rmodule-include-translation` and C++20 include-to-import rewriting rules. Risk: GMF vs module purview distinction is essential.

## `sources/llvm-project/clang/test/Modules/cxx20-module-file-info-macros.cpp`
Purpose: checks `-module-file-info` reports macro definitions for header units but not for named modules. Key macros: `FOO`, `CONSTANT`, `FUNC_Macro`, `REDEFINE`. Role: metadata inspection regression. Risk: macro undef/redefine behavior is part of expected output.

## `sources/llvm-project/clang/test/Modules/cxx20-module-file-info.cpp`
Purpose: verifies `-module-file-info` prints C++20 primary module, GMF submodule, imports, and exports correctly for simple named modules. Role: metadata reporting regression. Risk: index numbering matters.

## `sources/llvm-project/clang/test/Modules/cxx20-multiple-partitions.cpp`
Purpose: confirms one primary module can import/export multiple partitions (`A:Part1`, `:Part2`, `:Part3`). Role: partition bookkeeping regression. Risk: compile-only.

## `sources/llvm-project/clang/test/Modules/cxx20-partition-diagnostics-a.cpp`
Purpose: rejects partition imports outside module purview or in GMF without a module declaration. Role: basic partition-diagnostics regression. Risk: tiny but standards-critical.

## `sources/llvm-project/clang/test/Modules/cxx20-partition-redeclarations.cpp`
Purpose: demonstrates that declarations from interface partitions and primary interfaces are visible to module implementation units and implementation partitions. Key symbols: `do_something`, `helper1/2/3`. Role: positive redeclaration/visibility regression across named module units. Risk: no diagnostics expected.

## `sources/llvm-project/clang/test/Modules/cxx20.cpp`
Purpose: simple C++20 modules smoke test plus structured binding in a TU including modular declarations. Dependency: `decls.h`. Role: ensures base C++20 language constructs coexist with Clang modules. Risk: compile-only.

## `sources/llvm-project/clang/test/Modules/cycles.c`
Purpose: verifies fatal diagnostic chain for cyclic module dependencies (`MutuallyRecursive1` <-> `MutuallyRecursive2`). Role: cycle detection regression. Risk: error wording/order is the key output.

## `sources/llvm-project/clang/test/Modules/declare-use-compatible.cpp`
Purpose: checks compatibility when mixing modules built with and without `-fmodules-decluse`/`-fmodules-strict-decluse`. Dependency: `b.h`. Role: confirms decluse enforcement is a use-site rule, not an incompatibility in PCM loading. Risk: compile-only.

## `sources/llvm-project/clang/test/Modules/declare-use-private-textual.cpp`
Purpose: strict-decluse regression using private/public textual headers and simulated build-system module maps. Role: ensures direct dependencies are enforced differently for public and private modules, including indirect and non-module headers. Risk/study notes: comments model Bazel-style public/private deps and explain expected failures well.

## `sources/llvm-project/clang/test/Modules/declare-use-textual.cpp`
Purpose: decluse check for textual headers, where `textual.h` indirectly includes `a.h` from an undeclared direct dependency. Role: textual-header validation regression. Risk: behavior can be disabled with `-fno-modules-validate-textual-header-includes`.

## `sources/llvm-project/clang/test/Modules/declare-use.S`
Purpose: assembly-language decluse smoke test including `s.h`. Role: ensures decluse enforcement survives through the driver/assembler path. Risk: compile-only.

## `sources/llvm-project/clang/test/Modules/declare-use1.cpp`
Purpose: positive/negative decluse test for module `XG` with direct headers `g.h`, `e.h`, `i.h`, `sub.h`, but not indirect `f.h`. Role: canonical decluse user-side diagnostic regression. Risk: expected single dependency error.

## `sources/llvm-project/clang/test/Modules/declare-use2.cpp`
Purpose: same decluse idea for module `XH`: `h.h` and `e.h` allowed, `f.h` not. Role: second direct-vs-indirect dependency case. Risk: minimal.

## `sources/llvm-project/clang/test/Modules/declare-use3.cpp`
Purpose: decluse validation when headers are preincluded via multiple `-include` flags instead of source `#include`s. Role: ensures dependency checking is not bypassed by command-line includes. Risk: expected error still tied to `f.h`.

## `sources/llvm-project/clang/test/Modules/declare-use4.cpp`
Purpose: verifies macro-controlled include in `j.h` can still be decluse-valid when it resolves to an allowed header. Role: decluse with conditional textual inclusion. Risk: depends on `ALLOWED_INC`.

## `sources/llvm-project/clang/test/Modules/declare-use5.cpp`
Purpose: simple positive decluse case for submodule export/use resolution with `sub.h`. Role: “should compile” baseline. Risk: none.

## `sources/llvm-project/clang/test/Modules/deferred-lookup.cpp`
Purpose: tests that deferred lookup in imported headers resolves to an already-declared `N::f(int)`. Dependency: `b.h` from `Inputs/deferred-lookup`. Role: template/deferred lookup after module import regression. Risk: compile-only.

## `sources/llvm-project/clang/test/Modules/demote-var-def.cpp`
Purpose: complex regression involving many explicitly-built modules and libc++-style inline namespaces/concepts, ensuring variable definitions are not mishandled across transitive modules. Key symbols: `std::is_same_v`, `decay_t`, concept `coroutine_result`, `Co<void>`. Role: module merge / dependency graph robustness regression. Risk: mostly build-graph orchestration; headers are minimal stubs.

## `sources/llvm-project/clang/test/Modules/dependency-gen-vfs.c`
Purpose: checks dependency-file generation with a VFS overlay maps the real underlying header, not only the virtual path. Role: module + VFS + depfile regression. Risk: exact depfile contents/order matter.

## `sources/llvm-project/clang/test/Modules/derived_class.cpp`
Purpose: verifies an exported template function can use inherited members/enums/statics from a non-exported included base template. Dependencies: `bar.h`, exported `foo<T>()`. Role: reachability and template instantiation regression for derived classes. Risk: hidden base API must still be reachable through the exported template definition.

## `sources/llvm-project/clang/test/Modules/diag-flags.cpp`
Purpose: distinguishes diagnostics produced while building a module from diagnostics in the module user, under implicit vs explicit PCM builds and varying `-W`/`-Werror`. Dependency: `diag_flags.h`. Role: warning-state serialization and application regression. Risk: matrix is dense; key rule is “explicit PCM uses build-time warning state, user TU uses current warning state.”

## `sources/llvm-project/clang/test/Modules/diag-mappings-affecting.c`
Purpose: ensures pruning non-affecting module map files happens before serializing diagnostic pragma mappings. Role: avoids corrupt serialized offsets when textual/non-affecting maps are present. Risk: silent compile-only regression.

## `sources/llvm-project/clang/test/Modules/diag-mappings.c`
Purpose: verifies exactly the right diagnostic pragma mappings are serialized into a PCM and in deterministic diagnostic-ID order. Role: serialization determinism regression. Risks/study notes: the inline header intentionally triggers lex/parse/sema warnings while only three selected mappings should persist.

## `sources/llvm-project/clang/test/Modules/diag-pragma-nonaffecting.cpp`
Purpose: regression where explicit-module pragma diagnostic mappings were corrupted by non-affecting module maps. Key symbols: `suppressed`, `unsuppressed`. Role: ensures per-module pragma state is preserved and applied during template instantiation. Risk: warning suppression versus non-suppression is the observable.

## `sources/llvm-project/clang/test/Modules/diag-pragma.c`
Purpose: Objective-C test that pragma diagnostic state in imported module code does not leak incorrectly, while user-TU diagnostics still fire on assignment-in-condition. Role: pragma-state deserialization regression. Risk: macro `DIAG_PRAGMA_MACRO` comes from input module.

## `sources/llvm-project/clang/test/Modules/diag-pragma.cpp`
Purpose: C++ counterpart checking module-built diagnostic state controls warnings from templates in the module, while user-file diagnostic state controls local expressions only. Key symbols: `f`, `g`, `DIAG_PRAGMA_MACRO`. Role: per-module pragma-state isolation regression. Risk: explicit PCM built with `-Werror=string-plus-int` changes expected severity.

## `sources/llvm-project/clang/test/Modules/diag-undefined-template.cpp`
Purpose: ensures warning text for undefined function templates imported through modules points to unreachable declarations correctly. Dependencies: `hoge.h`, `shared_ptr2.h`. Role: diagnostic-path regression. Risk: uses `grep` rather than `-verify` because warning occurs during module build.

## `sources/llvm-project/clang/test/Modules/diagnostic-options-mismatch.c`
Purpose: tests when mismatched diagnostic options trigger module rebuild, reuse, or skipped validation based on `-fmodules-skip-diagnostic-options` and `-fmodules-disable-diagnostic-validation`. Role: PCM validation policy regression. Risk: metadata inspection of stored diagnostic flags is part of the test.

## `sources/llvm-project/clang/test/Modules/diamond-pch.c`
Purpose: exercises a diamond module import graph through a PCH and then uses the imported APIs/structs. Role: regression for duplicated/transitive declarations through PCH+modules. Risk: pointer-type mismatch diagnostic ensures correct signature selection survives the graph.

## `sources/llvm-project/clang/test/Modules/diamond.c`
Purpose: same diamond import graph without PCH, via direct `@import diamond_bottom;`. Role: baseline regression for transitive import merging. Risk: identical expected mismatch as the PCH variant.

## `sources/llvm-project/clang/test/Modules/driver.c`
Purpose: driver-level check that `clang -fmodules` chooses a default module cache under `HOME` unless `-fmodules-cache-path` is provided. Role: command-line translation regression. Risk: only `-###` output matters.

## `sources/llvm-project/clang/test/Modules/duplicate-header-ownership.c`
Purpose: validates warning behavior when multiple modules claim the same header via explicit headers, umbrella headers, umbrella dirs, or excluded headers. Role: header ownership ambiguity regression. Risks/study notes: several positive and negative cases clarify when ownership conflicts are acceptable within the same module or after `exclude header`.

## `sources/llvm-project/clang/test/Modules/embed-files-compressed.cpp`
Purpose: checks that `-fmodules-embed-all-files` compresses highly repetitive embedded file contents effectively. Role: artifact-size regression for embedded-file PCM containers. Risk: depends on zlib/zstd availability and file-size threshold.

## `sources/llvm-project/clang/test/Modules/embed-files.cpp`
Purpose: tests that embedded-file PCMs can still satisfy imports after source headers are removed, and that differing declarations from embedded headers still diagnose properly. Role: embedded-source robustness regression. Risk: unsupported on Windows due to delete semantics.

## `sources/llvm-project/clang/test/Modules/emit-module-interface-pcm-input.cpp`
Purpose: ensures `clang_cc1` rejects trying to emit a module interface from an already-built `.pcm`. Role: robustness/error-path regression. Risk: simple loader validation.

## `sources/llvm-project/clang/test/Modules/enum-codegen.cpp`
Purpose: codegen regression for a variable template `var<T>` instantiated in a module importing another module that defines the same `union_type`. Role: ensures merged union type identity survives to constant initialization in IR. Risk: emitted global initializer shape is checked.

## `sources/llvm-project/clang/test/Modules/exception-spec.cpp`
Purpose: regression for noexcept-ness of destructors involving friend declarations and multiple inheritance after module import. Key symbols: `PR38627::X/Y/A/B`. Role: exception-spec merging and implicit destructor semantics regression. Risk: compile-only with `static_assert(noexcept(...))`.

## `sources/llvm-project/clang/test/Modules/exclude-header.c`
Purpose: tests module-map `exclude header` behavior by importing `x` and later `y`, with type `b` unavailable until the latter. Role: excluded-header visibility regression. Risk: minimal Objective-C-style import syntax.

## `sources/llvm-project/clang/test/Modules/explicit-build-cwd.c`
Purpose: confirms explicitly building the same module from different working directories yields byte-identical PCM output. Role: PCM reproducibility regression. Risk: absolute-path leakage would fail the diff.

## `sources/llvm-project/clang/test/Modules/explicit-build-diags.cpp`
Purpose: explicit-module build smoke test paired with serialized diagnostics output from a TU using the module. Dependency: `Inputs/explicit-build-diags`. Role: ensures consuming explicit PCMs still works with diagnostic serialization options. Risk: no inline assertions.

## `sources/llvm-project/clang/test/Modules/explicit-build-extra-files.cpp`
Purpose: verifies explicitly loading module files does not create implicit-cache side files like `modules.timestamp` or `modules.idx`. Role: explicit-build isolation regression. Risk: filesystem-side effects only.

## `sources/llvm-project/clang/test/Modules/explicit-build-flags.cpp`
Purpose: tests that explicitly loaded modules remain usable across many option changes (`-D`, `-W`, `-I`, PIC/PIE, static, sanitize, optimization) and that macro leakage behaves correctly. Role: configuration-mismatch policy regression for explicit PCMs. Risk: intentionally shows explicit modules ignore many context changes that would rebuild implicit modules.

## `sources/llvm-project/clang/test/Modules/explicit-build-inferred.cpp`
Purpose: explicitly builds and consumes an inferred framework module. Dependency: `<Inferred/Inferred.h>`. Role: inferred-submodule explicit-build regression. Risk: compile-only.

## `sources/llvm-project/clang/test/Modules/explicit-build-missing-files.cpp`
Purpose: checks that explicit PCMs lazily validate referenced files, tolerate missing embedded/modulemap files until needed, and produce targeted errors rather than cache-deletion advice. Role: robust loading/validation regression. Risks/study notes: many RUN cases manipulate file existence/mtime; good reference for which checks are eager versus demand-driven.

## `sources/llvm-project/clang/test/Modules/explicit-build-overlap.cpp`
Purpose: verifies explicit build works when modules overlap transitively and decluse remains satisfied regardless of build order (`a` then `b`, or `b` then `a`). Role: overlapping explicit-PCMs regression. Risk: no local diagnostics expected.

## `sources/llvm-project/clang/test/Modules/explicit-build-prefer-self.cpp`
Purpose: builds two independent modules from the same map to ensure self-preference/selection logic does not mis-import the other. Role: explicit-build preference regression. Risk: build-only.

## `sources/llvm-project/clang/test/Modules/explicit-build-relpath.cpp`
Purpose: tests mixing relative and absolute `-fmodule-file=` paths, and detects duplicate definitions when two PCMs for the same logical module are loaded. Role: path canonicalization and duplicate-module detection regression. Risk: filesystem location is part of module identity handling.

## `sources/llvm-project/clang/test/Modules/explicit-build.cpp`
Purpose: comprehensive explicit-build regression covering chained modules, mixed implicit/explicit builds, duplicate logical modules, bad/nonexistent module files, transitive availability, and stale/changed dependent PCM detection. Role: core test for `-fmodule-file=` semantics. Risks/study notes: build graph and error-note chains are the main content.

## `sources/llvm-project/clang/test/Modules/explicitly-specialized-template.cpp`
Purpose: verifies an exported module template can use a non-exported explicit specialization (`foo<int>`) internally, while importers still cannot name `foo<int>` directly. Role: reachability vs visibility regression for explicitly specialized templates. Risk: good example of “usable indirectly, not name-visible.”

## `sources/llvm-project/clang/test/Modules/exponential-paths.cpp`
Purpose: stress test for module-import graph traversal with many re-exporting layers that could create exponential path exploration. Role: performance and robustness regression for explicit PCM loading. Risk: declarations are trivial; the graph depth/fanout is the real test.

## `sources/llvm-project/clang/test/Modules/export-in-non-modules.cpp`
Purpose: confirms `export` on a declaration outside a module interface is rejected. Role: simple syntax/semantic regression. Risk: minimal.

## `sources/llvm-project/clang/test/Modules/export_as_test.c`
Purpose: validates module-map diagnostics for illegal `export_as` re-exports and conflicting aliases. Role: module map semantic regression. Risk: no source logic; module map errors are the point.

## `sources/llvm-project/clang/test/Modules/extensions.c`
Purpose: tests custom module file extension blocks: serialization, metadata/version validation, hash participation, reader messages, and duplicate extension-name warnings. Dependency: `ExtensionTestA.h`. Role: PCM extensibility regression. Risks/study notes: inline expected errors/warnings explain extension compatibility semantics well.

## `sources/llvm-project/clang/test/Modules/extern_c.cpp`
Purpose: checks importing C and C++ modules inside `extern "C"`, `extern "C++"`, namespaces, and C mode. Role: linkage-spec and namespace placement diagnostics regression. Risks/study notes: matrix is broad; key rule is namespace imports are invalid and C++ module imports under `extern "C"` warn unless explicitly suppressed.

## `sources/llvm-project/clang/test/Modules/extern_c_bad.cpp`
Purpose: negative test for building bad `extern "C"`-related module input from `Inputs/module.modulemap`. Role: module-build diagnostics regression. Risk: all interesting content lives in inputs.

## `sources/llvm-project/clang/test/Modules/extern_cxx.cpp`
Purpose: validates `extern "C++"` block handling across pragma-defined submodules, including brace matching and module boundary errors. Role: parser state / module pragma regression. Risk: malformed nesting is intentional.

## `sources/llvm-project/clang/test/Modules/filename.cpp`
Purpose: ensures `__FILE__` in a module-owned header reflects the include path used to find it. Role: source-location fidelity regression. Risk: depends on preventing relative resolution from includer directory.

## `sources/llvm-project/clang/test/Modules/fmodules-validate-once-per-build-session.c`
Purpose: exhaustive test matrix for `-fmodules-validate-once-per-build-session` across system/user headers, forced validation, unchanged/changed inputs, and new/same build sessions. Role: cache validation policy regression. Risks/study notes: timestamp choreography is essential; comments clearly document intended validation/build behavior.

## `sources/llvm-project/clang/test/Modules/friend-definition-2.cpp`
Purpose: regression for inline friend function definitions inside class templates duplicated across modules, ensuring the primary definition stays associated with the correct template. Role: AST merge/ODR handling for friend definitions. Risk: Windows and non-Windows both exercised due to ABI differences.

## `sources/llvm-project/clang/test/Modules/friend-definition.cpp`
Purpose: simpler friend-definition merge test with imported modules `A`, `B`, `C`. Key symbols: `A<T>`, `operator+`, `func_1`. Role: ensures inline friend definitions from class templates remain callable after multiple imports. Risk: compile-only.

## `sources/llvm-project/clang/test/Modules/friend-inline-function-body.cpp`
Purpose: reproduces an issue where inline friend function bodies from macro-generated strong-int types could be mishandled across multiple modules. Key symbols: `StrongInt2`, `AbslHashValue`, `DEFINE_STRONG_INT_TYPE`, `CALL_HASH`. Role: merge/codegen robustness regression for friend functions instantiated in several modules. Risk: macro expansion and include order drive the bug.

## `sources/llvm-project/clang/test/Modules/getSourceDescriptor-crash.cpp`
Purpose: crash regression for debug info source descriptor generation when the same module/imported header is seen twice. Dependency: `h1.h`. Role: ensures DIImportedEntity/DIModule emission remains stable. Risk: debug-info only.

## `sources/llvm-project/clang/test/Modules/glob-delete-with-virtual-dtor.cpp`
Purpose: codegen regression for deleting destructors selecting between global and class-specific `operator delete` when imported from modules, especially on MSVC ABIs. Role: verifies emitted deleting destructor branches on the correct flags and calls the correct delete. Risk: target/ABI-specific IR pattern test.

## `sources/llvm-project/clang/test/Modules/global-init.cpp`
Purpose: checks a module-imported global object with constructor (`const a`) is initialized and usable in another global initializer (`x = a.f()`). Role: global initialization/codegen regression across module imports. Risk: relies on internal linkage and constructor calls showing in IR.

## `sources/llvm-project/clang/test/Modules/gmodules-codegenopts.c`
Purpose: ensures object-container module format (`-fmodule-format=obj`) remains loadable when compiled with optimization (`-O2`). Role: gmodules/PCH container robustness regression. Risk: compile twice to avoid in-memory cache masking issues.

## `sources/llvm-project/clang/test/Modules/gmodules-deduction-guide.cpp`
Purpose: debug-info regression for deduction guides in PCH/object-container output. Dependency: `gmodules-deduction-guide.h`. Role: ensures instantiated `S<A>` appears in DI metadata. Risk: asserts/`-debug-only=pchcontainer` required.

## `sources/llvm-project/clang/test/Modules/gmodules-nodebug.cpp`
Purpose: verifies `[[gnu::nodebug]]` alias template `__void_t` does not appear in generated debug info. Role: nodebug-attribute metadata regression. Risk: compile-only with debug output inspection.

## `sources/llvm-project/clang/test/Modules/gmodules-preferred-name-alias.cpp`
Purpose: debug-info regression ensuring preferred-name aliasing uses `Bar<char>` typedef but underlying type remains `Foo<char>`. Dependency: `gmodules-preferred-name-alias.h`. Role: DWARF preferred-name handling for module types. Risk: metadata shape only.

## `sources/llvm-project/clang/test/Modules/gmodules-preferred-name-typedef.cpp`
Purpose: same preferred-name debug-info check for a non-template typedef `Bar` over `Foo<char>`. Role: metadata naming regression. Risk: metadata shape only.

## `sources/llvm-project/clang/test/Modules/gnumode-non-benign.cpp`
Purpose: ensures submodules are built with the same GNU mode setting as the main compile (`-std=c++11` here, so `GNUMode=0`). Dependency: `module.h` from inputs. Role: language-option propagation regression. Risk: underlying module input is intentionally incompatible with GNU mode.

## `sources/llvm-project/clang/test/Modules/has_include_non_modular.c`
Purpose: checks `__has_include("textual.h")` inside a module-owned header does not trigger non-modular-include errors. Role: preprocessor/module interaction regression. Risk: compile-only.

## `sources/llvm-project/clang/test/Modules/header-attribs.cpp`
Purpose: verifies header attributes from module maps (textual vs modular ownership) affect decluse and explicit module building correctly. Dependencies: `foo.h`, `bar.h`, `baz.h`. Role: module-map header-attribute regression. Risk: comments note an unresolved oddity around `bar.h` discovery.

## `sources/llvm-project/clang/test/Modules/header-in-multiple-maps.cpp`
Purpose: smoke test that including the same header works even when multiple module maps can describe it. Dependency: `a.h`. Role: header ownership resolution across multiple maps. Risk: compile-only.


