## `sources/llvm-project/clang/test/CodeGenCXX/attr-annotate.cpp`
- Purpose: exercises C++ CodeGen for `annotate` on template member functions, fields, and globals, especially when annotation arguments include non-type template params, constexpr strings, and aggregate literals.
- Important symbols/config: `A<T,V>::test<I>` and `test2()` should emit `@llvm.global.annotations`; `B<T,V>::foo<T1,V1>::v` should emit chained `llvm.ptr.annotation` calls with synthesized `.args` constants. `RUN` uses `%clang_cc1 -emit-llvm` on x86_64 Linux and validates exact IR shapes with `FileCheck`.
- Dependencies/integration: depends on Clang lowering annotations into LLVM metadata globals and pointer-annotation intrinsics; also touches template instantiation and Itanium mangling.
- Risks: brittle against harmless IR naming/constant-packing changes, especially aggregate layout for `Struct<const T*>` and mangled symbol names. Good study point for how annotation payloads become constant metadata blobs versus runtime pointer annotations.

## `sources/llvm-project/clang/test/CodeGenCXX/attr-annotate2.cpp`
- Purpose: verifies edge-case annotation arguments: `_Generic` expressions fold to constants, while `void` expressions are represented as `undef` slots in the annotation args record.
- Important symbols/config: `j` uses `[[clang::annotate(..., _Generic(...))]]` and must lower to `llvm.var.annotation` with zero-initialized arg struct; `k` uses two `(void)` operands plus `7`, checked as `{ i8 undef, i8 undef, i32 7 }`.
- Dependencies/integration: covers C/C++ semantic evaluation feeding CodeGen annotation serialization, and `llvm.var.annotation` emission for locals.
- Risks: sensitive to front-end constant-evaluation rules for `_Generic` and to LLVM IR representation of valueless `void` operands. Useful for understanding how non-first-class annotation args degrade into placeholder metadata.

## `sources/llvm-project/clang/test/CodeGenCXX/attr-callback.cpp`
- Purpose: tests lowering of Clang’s `callback` attribute into LLVM `!callback` metadata on function definitions, including virtuals and explicit object parameters.
- Important symbols/config: `Base::no_args_*`, `this_unknown_this`, and `ExplicitParameterObject::*` validate index-based and identifier-based callback argument encoding; `Derived_2::virtual_1` intentionally lacks metadata when override omits the attribute.
- Dependencies/integration: relies on C++23 explicit object parameter syntax (`this T* self`), virtual dispatch semantics, and LLVM callback metadata schema such as `!{i64 1, i64 0, i1 false}`.
- Risks: semantic corner cases around overriding methods with/without callback metadata are only lightly documented here; TODO notes inconsistent callback attributes on one method may deserve diagnostics. Study this file for mapping user-facing callback syntax to metadata operand positions.

## `sources/llvm-project/clang/test/CodeGenCXX/attr-cleanup.cpp`
- Purpose: confirms `__attribute__((cleanup))` works in C++ namespace-qualified form and emits a destructor-like cleanup call at scope exit.
- Important symbols/config: local `void *fp __attribute__((cleanup(N::free)));` in `main` should generate a call to `_ZN1N4freeEPv`.
- Dependencies/integration: covers cleanup attribute handling in the C++ front end, name lookup for `N::free`, and scope-exit emission.
- Risks: minimal test surface; it checks only call presence, not exact lifetime ordering. Useful as a smoke test for C cleanup semantics surviving C++ name mangling.

## `sources/llvm-project/clang/test/CodeGenCXX/attr-cpuspecific-outoflinedefs.cpp`
- Purpose: validates multiversion member functions declared in-class and defined out-of-line with `cpu_specific`/`cpu_dispatch`, across Linux ifunc and Windows resolver-call models.
- Important symbols/config: `OutOfLineDefs::foo` has arities 1/2/3 with variants for `atom`, `ivybridge`, `sandybridge`; Linux checks alias + `ifunc` + resolver symbols, Windows checks dispatcher bodies using `musttail` calls. The inline definition of `foo(int,int,int)` serves as the fallback `.O` body.
- Dependencies/integration: exercises C++ overload resolution, out-of-line member definitions, target multiversioning, symbol naming per ABI, and resolver generation.
- Risks: highly ABI-specific and fragile to resolver-selection order changes. Good reference for how Clang names fallback/specific variants (`.O`, `.S`, `.R`) and when inline definitions become linkonce fallbacks.

## `sources/llvm-project/clang/test/CodeGenCXX/attr-cpuspecific.cpp`
- Purpose: basic member-function multiversioning test for `cpu_specific` + `cpu_dispatch`.
- Important symbols/config: `S::Func` has an `atom` body and a dispatch declaration over `ivybridge, atom`; Linux expects alias/ifunc/resolver, Windows expects a dispatcher function with `musttail` calls. Both require resolver attributes to include `disable_sanitizer_instrumentation`.
- Dependencies/integration: smaller companion to the out-of-line test, focusing on the standard resolver shape for a single method.
- Risks: only one target family and one member function; it assumes resolver attribute behavior stays stable. Useful baseline before reading more complex MV tests.

## `sources/llvm-project/clang/test/CodeGenCXX/attr-disable-tail-calls.cpp`
- Purpose: verifies `[[clang::disable_tail_calls]]` attaches the LLVM function attribute `"disable-tail-calls"="true"` only to annotated methods/declarations.
- Important symbols/config: annotated `B::m1`, declaration-only `B::m4`, and `D::m2` must carry the attribute; unannotated `B::m2`, `B::m3`, and `D::m1` must not.
- Dependencies/integration: covers attribute propagation through overrides and from declarations to emitted definitions.
- Risks: tests function attributes only, not whether generated callsites actually avoid tail-call formation. Good reminder that this is a callee-side IR attribute, not a direct source-level statement property.

## `sources/llvm-project/clang/test/CodeGenCXX/attr-exclude_from_explicit_instantiation.dont_assume_extern_instantiation.cpp`
- Purpose: ensures `exclude_from_explicit_instantiation` prevents `extern template` from suppressing definitions for marked members and nested entities.
- Important symbols/config: `Foo<T>` marks non-static/static member functions, a static data member, and a nested class/member function; `extern template struct Foo<int>;` is present, but `use()` must still force emission of all excluded pieces as `linkonce_odr`.
- Dependencies/integration: hits template instantiation policy, ODR emission, static data members, and non-recursive treatment of nested classes.
- Risks: subtle policy test; regressions would manifest as missing symbols rather than wrong runtime behavior. Study note: excluded members are treated as outside the extern-template suppression set.

## `sources/llvm-project/clang/test/CodeGenCXX/attr-exclude_from_explicit_instantiation.exclude_from_dllexport.cpp`
- Purpose: checks that `exclude_from_explicit_instantiation` takes precedence over `dllexport` on Windows-family targets for templates, virtuals, and non-template members.
- Important symbols/config: `BasicCase`, `ExportWholeTemplate`, and `Polymorphic` contrast exported explicit instantiations with excluded methods that should still emit locally and without `dllexport`; separate `MSC` and `GNU` prefixes cover MSVC and Itanium-on-Windows mangling/export IR.
- Dependencies/integration: combines template explicit instantiation, DLL storage class attributes, vtable emission, and excluded-member semantics.
- Risks: very ABI-sensitive, especially around vtable/export placement; negative checks use a second run because `implicit-check-not` and `-DAG` interact poorly. Good file for precedence rules: exclude beats DLL export even outside templates.

## `sources/llvm-project/clang/test/CodeGenCXX/attr-exclude_from_explicit_instantiation.exclude_from_dllimport.cpp`
- Purpose: mirrors the dllexport test for `dllimport`, ensuring excluded members are emitted locally rather than imported.
- Important symbols/config: `BasicCase`, `ImportWholeTemplate`, and `Polymorphic` compare imported non-excluded members versus excluded members that remain `linkonce_odr` definitions. The comments document a key ABI split: MSVC may instantiate virtuals via constructor-triggered vtable emission; Itanium suppresses them under explicit instantiation declarations.
- Dependencies/integration: template instantiation declarations, DLL import semantics, vtable rules, and ABI-dependent implicit instantiation behavior.
- Risks: highest complexity comes from ABI divergence; this is more of a policy lock than a single-codepath test. Study note: excluded members still override import decisions, but vtable side effects differ by ABI.

## `sources/llvm-project/clang/test/CodeGenCXX/attr-likelihood-if-branch-weights.cpp`
- Purpose: validates lowering of `[[likely]]`/`[[unlikely]]` on `if` bodies and nested statements into `llvm.expect` and loop metadata without running LLVM optimization passes.
- Important symbols/config: functions `f/g/h`, `NullStmt`, `IfStmt`, `WhileStmt`, `DoStmt`, `ForStmt`, `GotoStmt`, `ReturnStmt`, and `SwitchStmt` show where the expectation is attached: sometimes to the condition branch, sometimes to an inner nested branch. Common metadata such as TBAA, range, and `llvm.loop.unroll.disable` are also checked.
- Dependencies/integration: depends on Clang CFG/CodeGen placement of statement attributes before later LLVM lowerings.
- Risks: brittle to CFG reshaping; these tests pin exact basic-block structure. Good study file for distinguishing “attribute on enclosing statement” from “attribute on nested branch-producing statement.”

## `sources/llvm-project/clang/test/CodeGenCXX/attr-likelihood-if-vs-builtin-expect.cpp`
- Purpose: compares `[[likely]]`/`[[unlikely]]` with `__builtin_expect` after `opt -passes=lower-expect`, ensuring both yield identical `branch_weights`.
- Important symbols/config: paired functions (`ab1`/`al`, `ab0`/`au`, etc.) cover `&&`, `||`, `!`, ternary expressions, and forms with/without init-statements. Expected metadata is `2000:1` for likely and `1:2000` for unlikely.
- Dependencies/integration: spans Clang codegen plus LLVM’s `lower-expect` pass.
- Risks: this is sensitive to changes in LLVM’s canonical probabilities or how short-circuit expressions are broken into branches. Useful for studying semantic equivalence rather than raw IR shape at the Clang boundary.

## `sources/llvm-project/clang/test/CodeGenCXX/attr-likelihood-iteration-stmt.cpp`
- Purpose: verifies `[[likely]]`/`[[unlikely]]` on loop statements lower to `llvm.expect` on loop conditions, with diagnostics for infinite loops where the attribute has no effect.
- Important symbols/config: `wl/wu`, `fl/fu`, `frl/fru` show while/for/range-for behavior; `w_branch_elided` and `f_branch_elided` validate warning paths and absence of expectation when the branch is elided. Loop metadata differs slightly for range-for loops, where only unroll-disable remains.
- Dependencies/integration: Clang semantic diagnostics (`-verify`) and IR generation are both under test.
- Risks: exact metadata on loop backedges can shift if CodeGen loop canonicalization changes. Study note: infinite loops suppress branch prediction insertion because there is no exit branch to bias.

## `sources/llvm-project/clang/test/CodeGenCXX/attr-likelihood-switch-branch-weights.cpp`
- Purpose: checks branch-weight computation for `[[likely]]`/`[[unlikely]]` on `switch` cases, defaults, fallthrough groups, and case ranges.
- Important symbols/config: functions cover single-case, mixed likely/unlikely, fallthrough clusters, GNU case ranges (`case 1 ... 5`), and default labeling. `!prof` metadata values are asserted explicitly, including special handling when large ranges lower via a separate in-bounds branch.
- Dependencies/integration: depends on switch lowering strategy, including when Clang emits a range check branch instead of enumerating all cases.
- Risks: extremely numeric and brittle; any change in branch-weight distribution formulas will require mass updates. Good study file for Clang’s weight splitting across grouped/fallthrough cases.

## `sources/llvm-project/clang/test/CodeGenCXX/attr-loader-uninitialized.cpp`
- Purpose: tests `[[clang::loader_uninitialized]]`/`__attribute__((loader_uninitialized))` on globals and statics, ensuring they are emitted as `undef` rather than zero-initialized storage.
- Important symbols/config: covers plain globals, internal statics, local statics, arrays, trivial class objects, templates, and incomplete-template instantiations.
- Dependencies/integration: targets global variable emission, not runtime behavior; all checks are on initializers (`undef`) and linkage.
- Risks: no negative coverage for non-trivial types or rejected placements beyond one comment. Useful to see attribute placement differences like `double arr2 [[clang::loader_uninitialized]] [4];`.

## `sources/llvm-project/clang/test/CodeGenCXX/attr-mode-vector-types-tmpl.cpp`
- Purpose: validates `mode(...)` interactions with templates for scalar integers, integer vectors, float vectors, and instantiation using moded typedefs/enums.
- Important symbols/config: `CheckIntScalarTypes`, `CheckIntVectorTypes`, `CheckFloatVectorTypes`, and `CheckInstantiationWithModedType` confirm that template substitution preserves the lowered LLVM storage type (`i8`, `<8 x i16>`, etc.).
- Dependencies/integration: covers GNU mode attributes, vector_size, enum underlying mode, and template mangling/instantiation.
- Risks: only alloca types are checked, so semantic issues beyond layout/type lowering would escape. Good study note: moded typedefs remain semantically distinct in mangling but lower to the target-sized scalar/vector IR types.

## `sources/llvm-project/clang/test/CodeGenCXX/attr-mustprogress.cpp`
- Purpose: locks down when Clang emits `llvm.loop.mustprogress` metadata for loops under different C++ standards and `-ffinite-loops`/`-fno-finite-loops`.
- Important symbols/config: infinite obvious loops (`for(;;)`, `while(1)`, `do...while(1)`) should not get mustprogress; conditionally terminating loops like `while (a == b)` should in C++11+ and with `-ffinite-loops`. `compound1` shows a non-empty infinite loop body still should not gain mustprogress.
- Dependencies/integration: combines language-mode semantics with driver flags and loop metadata generation.
- Risks: semantics are subtle and standard-driven; misread comments could cause false expectations. This is a good map of Clang’s finite-loop policy rather than a general LLVM loop test.

## `sources/llvm-project/clang/test/CodeGenCXX/attr-musttail.cpp`
- Purpose: extensive coverage for `[[clang::musttail]]` on returns to free functions, member functions, function pointers, templates, virtual calls, sret returns, and trivial/local-object cases.
- Important symbols/config: `Func1`..`Func14`, `Foo::TailFrom*`, `Struct3::NonConstMemberFunction`, lambda/function-pointer tests, and aggregate-return tests all check `musttail call` preservation. It also runs `opt -passes=verify` to validate the produced IR.
- Dependencies/integration: exercises ABI compatibility rules, implicit object parameters, VLA cleanup interactions, trivial destructor elision, and sret lowering.
- Risks: very sensitive to calling-convention and ABI details; a small front-end change can invalidate many checks. Study note: musttail eligibility is about final lowered signature compatibility, not just apparent source-level similarity.

## `sources/llvm-project/clang/test/CodeGenCXX/attr-no-destroy-d54344.cpp`
- Purpose: regression test for a crash/incorrect-code path when `no_destroy` suppresses destructor registration for a global of a class with inherited non-trivial members.
- Important symbols/config: global `e g;` optionally has `__attribute__((no_destroy))`; runs compare normal behavior versus attribute and `-fc++-static-destructors=none/thread-local`. The key signal is presence/absence of `@__cxa_atexit`.
- Dependencies/integration: static initialization/destruction machinery, global ctor emission, and suppression flags.
- Risks: test is intentionally narrow and mostly asserts registration behavior, not full semantic correctness. Important study point: `no_destroy` should prevent teardown without breaking ctor emission.

## `sources/llvm-project/clang/test/CodeGenCXX/attr-notail.cpp`
- Purpose: checks `[[clang::not_tail_called]]` causes `notail` callsites when invoking annotated methods, including virtual dispatch.
- Important symbols/config: `foo1` exercises direct call (`m1`), virtual call through base (`m3`), reference-to-derived virtual override (`c.m4()`), and unannotated fallback (`m2`). The test explicitly checks one virtual call lacks `notail`, proving the attribute is not blanket-propagated.
- Dependencies/integration: callsite attribute selection depends on declaration selected by overload/virtual dispatch context.
- Risks: only callsite IR is checked, not callee function attributes. Useful contrast with `disable_tail_calls`, which is callee-side.

## `sources/llvm-project/clang/test/CodeGenCXX/attr-retain.cpp`
- Purpose: verifies `retain` plus `used` keep otherwise-discardable functions in `@llvm.used`, including constructors/destructors, merged declarations, and template instantiations.
- Important symbols/config: `X0` ctor/dtor, `X1::Nested::f1`, `merge_decl::func`, and `instantiate_member::S<int>::f` are expected in `@llvm.used`; `f0` lacks `used` and should not appear.
- Dependencies/integration: interacts with emission of inline/linkonce entities and global dead stripping metadata.
- Risks: distinction between `retain` alone and `used, retain` is central; this file suggests `retain` alone may be insufficient for emission if nothing else instantiates the symbol. Good reference for linker-retention semantics in Clang IR.

## `sources/llvm-project/clang/test/CodeGenCXX/attr-speculative-load-hardening.cpp`
- Purpose: checks function-level `speculative_load_hardening` and `no_speculative_load_hardening` attributes override default command-line settings consistently.
- Important symbols/config: `test1`/`test2` are positive forms, `test3`/`test4` negative forms, tested both with no flag, `-mspeculative-load-hardening`, and `-mno-speculative-load-hardening`.
- Dependencies/integration: function attributes in emitted LLVM IR are the contract; both GNU and C++11 attribute spellings are covered.
- Risks: only presence/absence of the IR attribute is checked, not actual hardened codegen. Good compact precedence test between per-function and TU-wide options.

## `sources/llvm-project/clang/test/CodeGenCXX/attr-target-clones-aarch64.cpp`
- Purpose: validates AArch64 `target_clones` for overloaded free functions and template member functions, including emitted ifuncs and resolver feature tests.
- Important symbols/config: `foo_ovl(int)` gets `fp16/default` clones; `MyClass<T1,T2>::foo_tml()` variants cover primary template, partial specializations, and explicit specialization. Resolvers inspect `@__aarch64_cpu_features` and select clone symbols such as `._Mfp16` or `._Msme-f64f64Mssbs`.
- Dependencies/integration: C++ overloads/templates plus AArch64 feature-bit initialization and ifunc-based multiversioning.
- Risks: feature masks and clone suffix naming are target-specific and brittle. Study note: specializations without `target_clones` remain ordinary functions and coexist beside ifunc-enabled instantiations.

## `sources/llvm-project/clang/test/CodeGenCXX/attr-target-clones-riscv.cpp`
- Purpose: exercises RISC-V `target_clones` over increasingly complex extension sets and explicit priorities.
- Important symbols/config: `foo1`..`foo9` generate clone sets and resolvers keyed off `@__riscv_feature_bits`; attributes verify target-feature strings for each clone (`+zbb`, `+zba`, `+v`, `+zvkt`, etc.). `bar()` ensures ordinary calls target the ifunc entrypoints.
- Dependencies/integration: RISC-V feature-bit discovery, clone ordering, and parsing of `arch=...` plus `priority=...` clauses.
- Risks: resolver ordering is the core invariant; a wrong priority policy would still compile but dispatch incorrectly. Good study file for how multifeature supersets and explicit priorities interact.

## `sources/llvm-project/clang/test/CodeGenCXX/attr-target-clones.cpp`
- Purpose: lightweight x86 `target_clones` smoke test for overloaded free functions and class template members/specializations.
- Important symbols/config: `overloaded(int)` and `overloaded(const char*)` both use clone sets; template `C<T,U>::foo()` is cloned in the primary template, an `int` partial specialization, and a `double,float` explicit specialization, while `C<float,U>::foo()` is plain.
- Dependencies/integration: focuses on call-site behavior (`use_overloaded`, `uses_specialized`) rather than full resolver internals, complementing the more detailed MV tests.
- Risks: minimal check surface means dispatch bugs could slip through if function bodies still exist but resolution is wrong. Study note: explicit specializations may independently opt in/out of target cloning.

## `sources/llvm-project/clang/test/CodeGenCXX/attr-target-mv-diff-ns.cpp`
- Purpose: ensures target multiversioning keeps namespace-separated overload families distinct.
- Important symbols/config: global `foo(int)` and `ns::foo(int)` each have `sse4.2`, `arch=sandybridge`, `arch=ivybridge`, and `default` variants. `bar()` must call the correct resolver/ifunc for each namespace-scoped function.
- Dependencies/integration: name mangling, MV resolver generation, and ABI differences between Itanium ifunc and Windows resolver wrappers.
- Risks: protects against accidental cross-family merging keyed only by unqualified name/signature. Good file for symbol-identity rules in MV clustering.

## `sources/llvm-project/clang/test/CodeGenCXX/attr-target-mv-func-ptrs.cpp`
- Purpose: checks that taking addresses of multiversioned functions and member functions yields resolver/ifunc entrypoints, not a particular clone.
- Important symbols/config: `FuncPtr Free = &foo;`, `MemFuncPtr Member = &S::foo;`, and call to `f(foo, &S::foo)` are the core cases. Linux stores ifunc symbols; Windows stores resolver functions.
- Dependencies/integration: function pointer representation, member-function pointer encoding, and MV callable indirection.
- Risks: ABI-sensitive, especially member-function pointer layout. Study note: address-taking must preserve dispatch semantics, so the public entry is the resolver/ifunc, not `.sse4.2` or default.

## `sources/llvm-project/clang/test/CodeGenCXX/attr-target-mv-inalloca.cpp`
- Purpose: validates MV dispatch for by-value C++ objects on ABIs with different parameter passing, especially 32-bit MSVC `inalloca`.
- Important symbols/config: `bar(Foo o)` has default/sse4.2/ivybridge variants; `usage()` calls the resolver with a by-value `Foo`. Windows i686 uses `ptr inalloca(<{ %struct.Foo }>)`, Win64 uses a `dead_on_return` pointer, while Linux/Darwin explicitly must not mention `inalloca`.
- Dependencies/integration: combines target MV with ABI-lowered object passing and `musttail` forwarding from resolver to clone.
- Risks: subtle ABI breakage test; resolver signatures must exactly match clone signatures for `musttail`. Good study file for why MV dispatch has to mirror the lowered ABI, not the source signature.

## `sources/llvm-project/clang/test/CodeGenCXX/attr-target-mv-member-funcs.cpp`
- Purpose: broad member-function MV coverage: regular methods, assignment operator, conversion operator, out-of-line definitions, and class templates.
- Important symbols/config: `S::foo`, `S::operator=`, `ConvertTo::operator S`, `S2::foo`, and `templ<T>::foo` each form MV families with default and architecture-specific variants. `bar`, `bar2`, and `templ_use` ensure uses go through ifuncs/resolvers.
- Dependencies/integration: member operators and conversion operators are integrated into the same MV machinery as ordinary methods; template instantiations generate separate resolver families per specialization.
- Risks: complex symbol naming and operator mangling make this brittle. Study note: MV applies to special member-like operators too, not just plain named functions.

## `sources/llvm-project/clang/test/CodeGenCXX/attr-target-mv-modules.cpp`
- Purpose: regression test for MV declarations imported from multiple Clang modules, ensuring the resolver does not accumulate duplicate target entries.
- Important symbols/config: modules `A` and `B` both declare `f()` with `default` and `sse4.2`; after importing both, `g()` calls `f()`. Negative checks require resolver returns for each target only once.
- Dependencies/integration: Clang modules merge declarations before MV family construction.
- Risks: this protects against duplicate resolver branches from repeated declarations across module boundaries. Good study note: MV family dedup must work at module-import merge time.

## `sources/llvm-project/clang/test/CodeGenCXX/attr-target-mv-out-of-line-defs.cpp`
- Purpose: out-of-line definition variant of x86 target MV for a member function.
- Important symbols/config: `S::foo(int)` has `default`, `sse4.2`, and `arch=ivybridge` definitions out of class, with a declared but undefined `arch=sandybridge` variant. `bar()` must call the ifunc/resolver entry.
- Dependencies/integration: same MV machinery as inline member tests, but with family assembly across separated declarations/definitions.
- Risks: catches regressions where out-of-line variants fail to coalesce into one MV group. Good complement to the more expansive member-function file.

## `sources/llvm-project/clang/test/CodeGenCXX/attr-target-mv-overloads.cpp`
- Purpose: confirms distinct overloads with the same source name each get their own MV family.
- Important symbols/config: `foo_overload(int)` and `foo_overload(void)` each have the four-version x86 MV set; `bar2()` calls both families.
- Dependencies/integration: overload resolution must occur before MV family grouping, and resolver/ifunc names must be signature-specific.
- Risks: protects against accidentally merging overloads into one resolver set. Good simple counterpart to the namespace-differentiation test.

## `sources/llvm-project/clang/test/CodeGenCXX/attr-target-version-riscv.cpp`
- Purpose: tests RISC-V `target_version` multiversioning, which is similar to `target_clones` but driven by multiple separate declarations/definitions instead of one attribute list.
- Important symbols/config: `foo1`..`foo7` model different extension sets and priority orderings; all should produce ifuncs and resolvers against `@__riscv_feature_bits`. `bar()` calls a subset just to force emission/use.
- Dependencies/integration: feature parsing, default version handling, resolver ordering, and RISC-V target-feature string generation.
- Risks: like the clone test, resolver precedence is the real contract. Study note: declaration order is not always dispatch order; explicit priorities and feature subsets dominate.

## `sources/llvm-project/clang/test/CodeGenCXX/attr-target-version.cpp`
- Purpose: comprehensive AArch64 `target_version` test for free functions and class members, including cases where only one non-default version exists and thus no resolver should be emitted.
- Important symbols/config: `foo(int)`, `foo()`, and `MyClass::goo(int)` are full MV families; `unused_with_*` methods probe when Clang emits only a versioned symbol versus a resolver plus default. Resolvers query `@__aarch64_cpu_features` and return clone names like `._Mcrc`, `._Mdotprod`, `._Msve`.
- Dependencies/integration: declaration merging, implicit/default-version inference, and resolver generation thresholds.
- Risks: many subtle declaration-order cases; useful for understanding when a default declaration alone is enough to suppress or require a resolver. This is one of the best policy references for AArch64 target-version semantics.

## `sources/llvm-project/clang/test/CodeGenCXX/attr-used-member-function-implicit-instantiation.cpp`
- Purpose: regression test that `__attribute__((used))` on a templated member function forces emission on implicit class template instantiation.
- Important symbols/config: `InstantiateUsedMemberDefinition::S<T>::f()` should be emitted for `S<int>` even though the function is not otherwise called.
- Dependencies/integration: template instantiation plus used-attribute emission policy.
- Risks: narrow but important; without it, `used` on templated members could be silently ignored. Good minimal reference for PR17480 behavior.

## `sources/llvm-project/clang/test/CodeGenCXX/attr-used.cpp`
- Purpose: checks `__attribute__((used))` on C++ inline ctors/dtors, nested-class methods, and delayed-emission methods.
- Important symbols/config: `X0` ctor/dtor must be emitted; `X1::Nested::f` must be emitted despite being inline/nested; `X2::bar` being `used` should also force `foo` emission once its body is parsed.
- Dependencies/integration: front-end deferred emission queue and inline method handling.
- Risks: mostly emission-order/regression coverage, not semantic runtime behavior. Study note: `used` can pull in dependencies required by the referenced body, not just the annotated function itself.

## `sources/llvm-project/clang/test/CodeGenCXX/attr-x86-interrupt.cpp`
- Purpose: verifies x86/x86_64 `interrupt` attribute lowers to `x86_intrcc` and keeps functions in the used lists across Linux and Windows ABIs.
- Important symbols/config: free `foo7`, namespaced `S::foo8`, and static member `St::foo9`; parameter `uword` tracks 32-bit vs 64-bit second-parameter width. Linux uses `@llvm.compiler.used`, Windows uses `@llvm.used`.
- Dependencies/integration: target-specific calling convention lowering, byval treatment of the interrupt frame argument, and ABI-dependent used-list choice.
- Risks: exact signature details are target- and ABI-sensitive. Good study file for emitted calling convention plus symbol-retention behavior.

## `sources/llvm-project/clang/test/CodeGenCXX/attr-x86-no_caller_saved_registers.cpp`
- Purpose: confirms `no_caller_saved_registers` becomes an LLVM function attribute and is applied to indirect calls through annotated function pointers.
- Important symbols/config: `foo`, `S::bar`, `St::baz`, and global function pointer `foobar`; `main` checks the loaded function pointer is called with callsite attribute bundle `#[[ATTRS1]]`.
- Dependencies/integration: function and variable attribute propagation into indirect-call sites.
- Risks: only x86_64 targets are covered here. Study note: the attribute matters both on definitions and on calls through a pointer type carrying the attribute.

## `sources/llvm-project/clang/test/CodeGenCXX/attr.cpp`
- Purpose: miscellaneous attribute smoke tests for function alignment and ELF aliasing in C++.
- Important symbols/config: `foo` and `C::bar*` verify alignment lowering (`align 1024` or rounded `align 2`); `extern "C" int test2() __attribute__((alias("_Z5test1v")));` checks aliasing a mangled C++ symbol.
- Dependencies/integration: Itanium mangling, IR function alignment, and alias emission.
- Risks: the `aligned(1)`/`aligned(2)` rounding behavior is target/backend dependent enough to be worth preserving. Good tiny file for mixed attribute lowering basics.

## `sources/llvm-project/clang/test/CodeGenCXX/attribute_internal_linkage.cpp`
- Purpose: validates `internal_linkage` on functions, variables, class members, and whole classes.
- Important symbols/config: standalone `f/g`, class `A` member data/functions/ctor/dtor, class-level attributed `B`, and forward-declared attributed `C` all must emit internal symbols/globals.
- Dependencies/integration: linkage selection is applied through declarations, member synthesis, and class-scope propagation.
- Risks: constructor/destructor dual-symbol emission (`C1/C2`, `D1/D2`) makes this more than a simple function test. Study note: class-level `internal_linkage` affects all members, even when the class is only forward-declared with the attribute.

## `sources/llvm-project/clang/test/CodeGenCXX/auto-var-init-attr.cpp`
- Purpose: checks how `__declspec(no_init_all)` disables `-ftrivial-auto-var-init=zero` at function and type scope.
- Important symbols/config: `test_no_attr` should zero-initialize locals; `test_attr_on_function` should skip all auto-init due to function attribute; `test_attr_on_decl` should skip for variables whose types carry `no_init_all`.
- Dependencies/integration: MS-style declspec attributes interacting with Clang’s trivial auto-init pass.
- Risks: only zero mode is tested here, not pattern mode. Good study note: disabling can be applied at the enclosing function or per-type declaration.

## `sources/llvm-project/clang/test/CodeGenCXX/auto-var-init-max-size.cpp`
- Purpose: tests `-ftrivial-auto-var-init-max-size` thresholds for pattern and zero initialization across scalars, arrays, structs, VLAs, and `__builtin_alloca`.
- Important symbols/config: `foo(unsigned n)` declares variables with sizes 1, 8, 1024, 1028, and 4096 bytes; checks distinguish always-initialized dynamic-size allocations/VLAs from threshold-controlled fixed-size locals. `!annotation` metadata marks inserted auto-init stores/memsets.
- Dependencies/integration: Clang’s trivial auto-init lowering, size accounting, and constant template data for pattern VLA initialization.
- Risks: comments encode the policy matrix; this is a dense regression surface for both heuristics and emitted IR forms. Useful study file for understanding what “max size” does and does not cap.

## `sources/llvm-project/clang/test/CodeGenCXX/auto-var-init-stop-after.cpp`
- Purpose: verifies `-ftrivial-auto-var-init-stop-after=N` limits how many variables receive automatic initialization, for both pattern and zero modes.
- Important symbols/config: `foo(unsigned n)` declares five relevant auto-init candidates in a known order: scalar, array, VLA, pointer, builtin-alloca object. Different prefixes check where initialization stops and that warning messages mention the configured limit.
- Dependencies/integration: depends on deterministic local-variable visitation order in Clang’s auto-init pass and diagnostic emission.
- Risks: ordering-sensitive by design; innocuous rearrangements in CodeGen could require updates. Study note: this flag is a hard cap on application count, not byte count, and dynamic objects count too.
