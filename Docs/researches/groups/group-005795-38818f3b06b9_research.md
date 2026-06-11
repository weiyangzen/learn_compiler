## `sources/llvm-project/clang/test/CodeGenCXX/stack-reuse-exceptions.cpp`
Exercises lifetime marker emission for temporary aggregates across normal and exceptional paths, both with plain cleanups and inside `try`/`catch`. Key symbols are `Large`, `NontrivialDtor`, and the three test functions; `-O1`, exceptions enabled, and `-simplifycfg-sink-common=false` are required so `invoke` and `llvm.lifetime.*` remain visible. Integration role is Clang IR cleanup generation under EH; the visible risk is the documented gap for aggregate by-value temporaries, which is worth studying alongside any future stack-slot reuse changes.

## `sources/llvm-project/clang/test/CodeGenCXX/stack-reuse-miscompile.cpp`
Regression for a lifetime-overlap bug in chained temporary construction on ARM C++03. The critical expression `T("[").concat(T(s)).str()` must keep three `T` temporaries alive through `str()`, and the checks explicitly require three allocas with overlapping lifetimes. Study note: the FIXME already marks one non-optimal lifetime-start placement, so this test is both a correctness guard and a hint about remaining optimization headroom.

## `sources/llvm-project/clang/test/CodeGenCXX/stack-reuse.cpp`
Covers stack-slot reuse when object lifetimes are disjoint, for RVO temporaries, named temporaries, and automatic objects of two sizes. `S_small`, `S_large`, and `Combiner` are the main fixtures; `FileCheck` verifies repeated `lifetime.start/end` around the same conceptual slot and also checks a case where distinct `Combiner` allocas are still needed. The threshold-size comments make this useful when auditing historical stack reuse heuristics or ABI-size rounding effects.

## `sources/llvm-project/clang/test/CodeGenCXX/static-assert.cpp`
Sanity test that `static_assert(true, "")` at namespace and function scope produces no diagnostics and does not disturb LLVM emission. Its purpose is small but important: CodeGen must tolerate semantic-only declarations cleanly.

## `sources/llvm-project/clang/test/CodeGenCXX/static-data-member-single-emission.cpp`
Ensures a templated static data member with dynamic initialization is emitted once even if referenced from multiple function templates and explicitly instantiated later. The checks focus on a single `llvm.global_ctors` entry and a single store to `the_count`. Integration-wise this guards duplicate dynamic-initializer emission and is relevant to COMDAT/ODR refactors.

## `sources/llvm-project/clang/test/CodeGenCXX/static-data-member.cpp`
Broad coverage for static data member emission: plain `static const`, template statics with internal linkage, guarded template statics, constant folding through member lookup, and static members in unions. The ELF vs Mach-O split is important because COMDAT handling differs, and several checks verify whether guards are present or absent in the right cases. High-risk areas are duplicate initialization, wrong linkage/visibility, and misclassifying constant-initialized members as needing runtime stores.

## `sources/llvm-project/clang/test/CodeGenCXX/static-destructor.cpp`
Verifies how global destructors are registered with `__cxa_atexit` across ABIs whose destructor signatures differ. On x86 and ARM, `Foo::~Foo` can be registered directly; on wasm a wrapper function must be emitted and registered instead. This is ABI-sensitive binary-tooling coverage for destructor pointer typing and calling convention tolerance.

## `sources/llvm-project/clang/test/CodeGenCXX/static-init-1.cpp`
Checks which namespace-scope variables generate runtime initializer calls and that the `func1` initializations appear exactly where expected among mixed `static` and non-`static` globals. `count`, `loader_*`, `func1`, and `func2` are the key pieces. The risk here is initializer ordering drift or accidental duplication when global-init emission is rearranged.

## `sources/llvm-project/clang/test/CodeGenCXX/static-init-2.cpp`
Regression that `int y = x() & 0;` must not crash constant-expression emission just because the value is foldable while the initializer has side effects. The study point is that constant-value availability and constant-emission legality are separate decisions.

## `sources/llvm-project/clang/test/CodeGenCXX/static-init-3.cpp`
Tests a template static reference member initialized via `X1<T>::get()` where `get()` itself touches a local static and a static reference. The important symbols are `X0`, `X1`, `instance`, and the two `X2` specializations; the checks look for linkonce globals for those references. This guards pre-execution-time instantiation and initialization ordering for recursive-looking template statics.

## `sources/llvm-project/clang/test/CodeGenCXX/static-init-4.cpp`
Simple constant-initialization test for a union holding a vector type. The visible configuration is `-std=c++11` on Linux, and the check ensures the union global is emitted with the expected `<4 x float>` constant payload. It is mainly useful when reviewing aggregate constant-lowering for vector/union combinations.

## `sources/llvm-project/clang/test/CodeGenCXX/static-init-inline-variable.cpp`
C++17 inline-variable sequencing test across three patterns: deferred scalar chain, mixed object/scalar chain, and non-deferred object chain. The entire point is the order of `llvm.global_ctors` entries keyed to the inline variable symbols. Risk is wrong dependency ordering among inline variables with dynamic initialization, especially when object constructors and scalar expressions interleave.

## `sources/llvm-project/clang/test/CodeGenCXX/static-init-variable-template.cpp`
Same sequencing idea as the previous file, but for C++14 variable templates computing Fibonacci values. The recursive dependencies in `Fib` and `Fib2` are encoded as ordered `llvm.global_ctors` entries. This is a good reference when studying how Clang schedules dynamic initialization for variable template specializations.

## `sources/llvm-project/clang/test/CodeGenCXX/static-init-wasm.cpp`
Covers WebAssembly-specific static initialization rules: tentative definitions must not become common blocks, guarded local statics use ARM-style low-bit tests when atomics and bulk memory are available, and fallback code paths avoid `__cxa_guard_acquire` without those features. It also checks normal global constructor emission for `A theA`. High-risk integration points are target-feature-conditioned guard ABI and address/alignment differences between wasm32 and wasm64.

## `sources/llvm-project/clang/test/CodeGenCXX/static-init.cpp`
Large mixed regression suite for static and thread-safe initialization, inline functions with statics, local statics in constructors/destructors and local classes, and a C++20 path where a `static const` object with constexpr destructor can be emitted as a constant. The main dependencies are `__cxa_guard_*`, `__cxa_atexit`, versioned checks (`CHECK98`, `CHECK11`, `CHECK20`), and many mangled guard/global names. Study this file when touching local-static emission because it covers linkage, COMDAT, guard sharing across ctor/dtor variants, and constant-vs-dynamic initialization boundaries.

## `sources/llvm-project/clang/test/CodeGenCXX/static-initializer-branch-weights.cpp`
Validates branch-weight metadata on lazy initialization checks for static locals and thread-local statics, while ensuring global or inline global initializers do not gain `!prof`. `S`, `A`, `B<T>`, `f()`, and `tls_init()` are the relevant symbols. The integration role is subtle optimizer guidance; wrong metadata placement can perturb hot/cold modeling or indicate the wrong initialization path classification.

## `sources/llvm-project/clang/test/CodeGenCXX/static-local-in-local-class.cpp`
Regression suite for static locals referenced from nested local classes, lambdas, blocks, deduced-return helpers, and label-address initializers before the enclosing function body has been emitted. The important behavior is that deferred internal globals such as `l1`, `n`, or `q` still materialize when only inner call operators are emitted. Risks are emission-order crashes and missing static-local definitions for nested synthesized functions.

## `sources/llvm-project/clang/test/CodeGenCXX/static-member-variable-explicit-specialization.cpp`
Extensive coverage of static member variable explicit specializations, ordered vs unordered dynamic initialization, ELF/Mach-O differences in `llvm.global_ctors`, `llvm.used`, and a `selectany` mode. The visible template families are `A`, `S`, variable templates `x`, namespaces `ns`, and recursive `Fib`/`Fib2`. This is a strong integration file for dynamic-init grouping and linker-retention semantics; the failure modes are duplicate init stubs, missing ordered init in `_GLOBAL__sub_I`, or wrong linkage on specialized variables.

## `sources/llvm-project/clang/test/CodeGenCXX/static-mutable.cpp`
Checks that a `static const S` with a `mutable` field is emitted as a mutable global rather than a constant. The code is tiny, but it protects against const-propagation mistakes that would make `++s.n` invalid at IR level.

## `sources/llvm-project/clang/test/CodeGenCXX/std-byte.cpp`
Verifies TBAA modeling: `std::byte` should alias like `char`, but unrelated enums named `byte` in other namespaces should retain distinct type metadata. The important outputs are the `!tbaa` nodes `TBAA11` vs `TBAA12/14/16`. This is directly relevant to optimizer safety because incorrect alias classification can miscompile stores.

## `sources/llvm-project/clang/test/CodeGenCXX/stmtexpr.cpp`
Deep regression suite for GNU statement-expressions in C++: temporary construction/destruction, array-to-pointer decay, gotos out of cleanup scopes, scalar/lvalue/complex spill behavior for dominance, and volatile-load preservation. Key fixtures are `A`, `B`, several `foo*` functions, and `cleanup_exit_*` cases with explicit `FileCheck` control-flow expectations. High-risk area is cleanup generation when branches exit a full-expression, because the test explicitly checks spill/reload strategy to preserve SSA dominance.

## `sources/llvm-project/clang/test/CodeGenCXX/strict-vtable-pointers-GH67937.cpp`
Windows/MSVC regression under `-fstrict-vtable-pointers` for ctor code involving virtual bases. The checks require storing the vbtable, laundering `%this`, and then calling the base constructors in the right sequence. Its role is narrow but ABI-critical: missing `llvm.launder.invariant.group` here can let optimizers reuse stale dynamic-type assumptions.

## `sources/llvm-project/clang/test/CodeGenCXX/strict-vtable-pointers.cpp`
Main stress test for `-fstrict-vtable-pointers`, spanning constructors, destructors, placement new, unions, pointer comparisons, member access, casts to/from `void*` or integers, incomplete types, and required module flags. Important symbols include `llvm.launder.invariant.group`, `llvm.strip.invariant.group`, many dynamic/static class hierarchies, and numerous call sites that should or should not get barriers. This is high-value integration coverage because both over-insertion and under-insertion can cause either missed optimization or unsound devirtualization.

## `sources/llvm-project/clang/test/CodeGenCXX/switch-case-folding-1.cpp`
Crash-only regression for constant-folded switch/case handling with nested `do`/`switch` and a case label embedded in a block. There are no IR assertions beyond successful compilation, so its value is parser/CFG-to-CodeGen robustness.

## `sources/llvm-project/clang/test/CodeGenCXX/switch-case-folding-2.cpp`
Checks that switch/case folding preserves reachable side effects, object lifetime, hidden `break`, hidden variable scope, and unusual `case` placement in labels. The `nested_scopes`, `scope_fallthrough`, `hidden_break`, `hidden_var`, and `case_in_label` functions are the most instructive. This file is useful for auditing CFG simplification interactions with cleanup scopes and lexical scope lowering.

## `sources/llvm-project/clang/test/CodeGenCXX/switch-case-folding.cpp`
Another crash regression for constant-folded nested switch/do-case structure, this time with a compile-time `switch (4)`. It overlaps with `switch-case-folding-1.cpp` but fixes the selector at compile time.

## `sources/llvm-project/clang/test/CodeGenCXX/symbol-partition.cpp`
Verifies that `-fsymbol-partition=foo` propagates to user globals, vtable/RTTI/typeinfo symbols, the chosen `ifunc`, and function definitions. The important symbols are `gv`, `S::f`, the vtable/typeinfo/type name symbols, and the resolver `f`. This matters to linker partitioning and any tool reading IR-level `partition` attributes.

## `sources/llvm-project/clang/test/CodeGenCXX/tail-padding.cpp`
ABI regression for copy/move constructor emission in the presence of virtual bases and `[[no_unique_address]]`, specifically how many bytes may be memcpy’d without trampling base subobjects. The three namespaces isolate cases where only 7 bytes are safe, where full 8-byte copies are valid, and where `[[no_unique_address]]` changes whether the virtual base overlaps. This is binary-layout-critical and should be studied before changing nvsize/data-size calculations.

## `sources/llvm-project/clang/test/CodeGenCXX/target-features-error.cpp`
Semantic/codegen diagnostic test ensuring `always_inline` functions/operators/ctors/dtors with `target("avx512f")` are rejected when called from contexts lacking that feature, including lambda bodies. The `TEST1`-`TEST4` partitions make the context changes explicit. The risk is feature-set leakage across lexical nesting or missed destructor diagnostics during cleanup generation.

## `sources/llvm-project/clang/test/CodeGenCXX/temp-order.cpp`
Runtime-style regression encoded as arithmetic on destructor side effects to prove temporary destruction order across `if`, `while`, `for`, comma, and short-circuit operators. `TempTracker`, `A`, `f0`-`f8`, and the `ORDER*` macros are the core mechanism. This is valuable when reasoning about sequencing guarantees and copy-elision side effects under optimization.

## `sources/llvm-project/clang/test/CodeGenCXX/template-anonymous-types.cpp`
Ensures anonymous enum types inside the same class are still distinct template arguments and receive distinct manglings and class-template instantiations. The visible key symbols are `S::FOO`, `S::BAR`, `f(T)`, and `X<T>`. The risk is mangling/type-identity collapse for anonymous types.

## `sources/llvm-project/clang/test/CodeGenCXX/template-anonymous-union-member-initializer.cpp`
Minimal acceptance test that a template class can initialize an anonymous union member (`d`) in its constructor, and that a global instantiation `A<int> a0;` codegens. Its integration role is basic anonymous-union member handling inside templates.

## `sources/llvm-project/clang/test/CodeGenCXX/template-arguments.cpp`
Large C++20 non-type template argument test spanning integers, unsigned wraparound, floating literals, enums, object pointers, subobject addresses, union members, member pointers, `_Complex` values, vector types, and reference NTTPs. The `id` helper is used to force runtime-style emission in the non-`constexpr` mode, while `CONST` checks the direct constant globals. This file is high-signal for mangling, structural value representation, constant evaluation, and subobject-address lowering.

## `sources/llvm-project/clang/test/CodeGenCXX/template-cxx20.cpp`
Targets two C++20 regressions: a lambda/pack-instantiation path that must reach `S<TagSet<E,k>>::U()`, and a reference NTTP pack fold that must assign through `G`. The checked outputs are a call into `U()` and a store into the instantiated global `i`. This is mostly about template instantiation correctness under newer language machinery.

## `sources/llvm-project/clang/test/CodeGenCXX/template-dependent-bind-temporary.cpp`
Regression for a dependent expression where `char((digit < 10 ? '0' : 'a') + digit) + result;` constructs a temporary `string`. The only direct check is that `IntToString<char>` is emitted, so the focus is “don’t crash / bind and destroy the dependent temporary correctly.”

## `sources/llvm-project/clang/test/CodeGenCXX/template-inner-struct-visibility-hidden.cpp`
Verifies that `-fvisibility=hidden` propagates through nested template structs, their methods, and a nested static data member. The expected symbols are hidden `weak_odr` globals/functions for `C<int>::Inner` and `Inner2`. Risk is visibility defaulting back to public on nested instantiated entities.

## `sources/llvm-project/clang/test/CodeGenCXX/template-instantiation.cpp`
Comprehensive extern-template and explicit-instantiation regression suite covering vtable emission, implicit member emission despite `extern template`, suppression of unnecessary members, friend-function definitions inside templates, and side-effectful static member initializers in unevaluated contexts. The named namespaces (`test0`-`test4`, `PR8505`, `PR10001`, `PR10666`) each exercise a distinct instantiation rule. This is a strong reference for when Clang should emit definitions versus declarations only.

## `sources/llvm-project/clang/test/CodeGenCXX/template-linkage.cpp`
Tests linkage of explicit template instantiations for members, whole classes, functions, and inline functions, plus a case involving a local class used as a template argument to a member function. It also checks that an `extern template` base/derived pair does not suppress an actually needed destructor. Primary risks are wrong `weak_odr` vs external linkage and mangling/linkage of local-type instantiations.

## `sources/llvm-project/clang/test/CodeGenCXX/template-param-objects-address-space.cpp`
C++20 structural NTTP object test for AMDGPU/SPIR-V default-address-space differences. The parameter object for `S{"hello world"}` must live in `addrspace(1)`, while user-facing pointers and calls may need `addrspacecast` into the default program address space. This is ABI/tooling relevant because a wrong address space on globals, return values, or callee signatures will break code generation downstream.

## `sources/llvm-project/clang/test/CodeGenCXX/template-param-objects-linkage.cpp`
Checks linkage of synthesized template parameter objects based on the linkage of their structural type or referenced globals. `S{"a"}` should become `linkonce_odr`, anonymous-namespace `UN{"b"}` should be internal, and `Foo{&m}` vs `Foo{&n}` should track public vs internal pointee linkage. The failure mode is almost entirely about incorrect linkage class on synthesized constants.

## `sources/llvm-project/clang/test/CodeGenCXX/template-param-objects-visibility.cpp`
Companion visibility test for synthesized template parameter objects: a hidden-visibility structural type `HN` should yield a hidden constant object for `g<HN{"b"}>()`. Small file, but it protects visibility propagation into compiler-generated NTTP storage.

## `sources/llvm-project/clang/test/CodeGenCXX/template-param-objects.cpp`
Baseline cross-ABI test for structural NTTP objects, pointer results from `begin/end`, and an anonymous-namespace structural type. The most important visible differences are Itanium vs MS ABI symbol names and that the anonymous-namespace parameter object is internal and non-COMDAT. Good study file for “what exact global is created for a structural NTTP value?”

## `sources/llvm-project/clang/test/CodeGenCXX/template-static-var-defer.cpp`
Minimal regression ensuring an unused templated static variable definition does not force any function emission at all. The `not grep define` run line is the essence: CodeGen should defer everything successfully.

## `sources/llvm-project/clang/test/CodeGenCXX/temporaries.cpp`
Very broad suite for temporary materialization, destruction, lifetime extension, reference binding to subobjects/bitfields/array elements, global lifetime-extended temporaries, return elision, conditional lifetime rules, and C++11 vs C++17 differences. Key integration points are `__cxa_atexit`, cleanup blocks, global temp symbols `_ZGR...`, and explicit ctor/dtor call ordering in many namespaces. This is one of the highest-risk files in the set because it couples semantic lifetime rules to IR cleanup structure and ABI-visible global initialization.

## `sources/llvm-project/clang/test/CodeGenCXX/thinlto-distributed-type-metadata.cpp`
Tests distributed ThinLTO backend handling of type tests with `-fwhole-program-vtables`. Pre-link IR should contain `llvm.public.type.test` + `llvm.assume`, while the optimized backend output must have those type tests lowered away and retain only the explicit builtin assume. This is pipeline integration coverage between Clang, ThinLTO indexing, and backend optimization.

## `sources/llvm-project/clang/test/CodeGenCXX/this-nonnull.cpp`
Checks how Clang annotates the implicit `this` pointer when null-pointer deletion assumptions are enabled or disabled. `Struct::ReturnsVoid` should take `nonnull`/`dereferenceable` normally, but only `dereferenceable_or_null` with `-fno-delete-null-pointer-checks`. This matters to optimization soundness and any pass that interprets parameter attributes.

## `sources/llvm-project/clang/test/CodeGenCXX/thiscall-struct-return.cpp`
MSVC ABI regression for `thiscall` methods returning aggregates by value on 32-bit Windows. Even small structs that would normally return in registers must use the hidden sret parameter under `thiscall`. Binary compatibility is the main concern.

## `sources/llvm-project/clang/test/CodeGenCXX/threadlocal_address.cpp`
Ensures loads/stores of thread-local globals and local statics are wrapped with `llvm.threadlocal.address`, with an `-O1` check showing common-subexpression elimination for the repeated access. Important symbols are `i`, the local `j`, and the intrinsic declaration with `memory(none)`. Risk is direct access to the TLS symbol or losing the target-independent TLS abstraction.

## `sources/llvm-project/clang/test/CodeGenCXX/threadsafe-statics-exceptions.cpp`
Exercises local static initialization when exceptions are enabled: acquire guard, construct `X`, register destructor, release guard, and if an exception occurs during initialization, abort the guard in the landing pad. The explicit `throw Y()` keeps the EH path present. This guards against stuck guard states and malformed exception cleanup.

## `sources/llvm-project/clang/test/CodeGenCXX/threadsafe-statics-no-atomic.cpp`
Thumbv6-M regression ensuring thread-safe local static initialization uses `__cxa_guard_acquire/release` directly without an atomic load fast-path. This is target-specific and useful when auditing how atomics availability influences guard lowering.

## `sources/llvm-project/clang/test/CodeGenCXX/threadsafe-statics.cpp`
Direct comparison of default thread-safe statics vs `-fno-threadsafe-statics`. The guard global changes from `i64` to `i8`, and the guarded function should either call `__cxa_guard_*` or avoid those helpers entirely. It is a compact reference for the configuration switch’s IR impact.

## `sources/llvm-project/clang/test/CodeGenCXX/throw-expression-cleanup.cpp`
Regression that `throw Error(X())` correctly destroys the temporary `X` on the EH path without spuriously freeing the exception object. The important sequence is constructing `Error`, invoking `__cxa_throw`, then landingpad cleanup calling `X::~X()`. This is a classic throw-cleanup correctness test.

## `sources/llvm-project/clang/test/CodeGenCXX/throw-expression-dtor.cpp`
Very small regression ensuring `throw *this;` from `B::ice_throw()` compiles in the presence of a base destructor. Its purpose is stability around copy/throw codegen, not detailed IR shape.

## `sources/llvm-project/clang/test/CodeGenCXX/throw-expression-typeinfo-in-address-space.cpp`
Checks address-space-correct declaration of `__cxa_throw` for AMDGPU/SPIR-V, specifically that the typeinfo pointer lives in `addrspace(1)` and the default-program-space variant differs on SPIR-V. This is ABI-relevant EH runtime plumbing.

## `sources/llvm-project/clang/test/CodeGenCXX/throw-expressions.cpp`
Covers throw in comma expressions, conditional expressions, lvalue-returning expressions, and a global reference initialized from a conditional with a throw arm. The `test5`/`test6` CFG checks are especially important because they verify branch structure and that throw arms end in `unreachable`. Good study file for expression-category preservation when one branch never returns.

## `sources/llvm-project/clang/test/CodeGenCXX/thunk-linkonce-odr.cpp`
Ensures thunks emitted for overriding methods in MI hierarchies use `linkonce_odr` rather than weak linkage. That matters for ODR semantics and linker behavior when multiple equivalent thunks appear across TUs.

## `sources/llvm-project/clang/test/CodeGenCXX/thunk-returning-memptr.cpp`
Regression for a thunk returning a member pointer aggregate on i686. The thunk must forward through the caller-provided sret slot with a tail call, not copy through a local temporary. ABI risk is incorrect return-object placement.

## `sources/llvm-project/clang/test/CodeGenCXX/thunk-use-after-free.cpp`
Crash regression around complex templated inheritance and virtual dispatch thunk generation under optimization. There are no `FileCheck` assertions; the value is that this pattern used to trip memory checking tools during compilation.

## `sources/llvm-project/clang/test/CodeGenCXX/thunks-available-externally.cpp`
Another stability test ensuring thunk emission does not assert when functions become `available_externally`, including cases with incomplete types, multiple inheritance, and virtual bases. It is focused on optimizer-time cloning/emission robustness.

## `sources/llvm-project/clang/test/CodeGenCXX/thunks-ehspec.cpp`
Ensures thunks for `noexcept` secondary overrides do not wrap calls in EH terminate scopes, even for varargs. The checks require plain `tail call` / `musttail call` instead of `invoke`. This is important for keeping thunk IR minimal and exception-spec-correct.

## `sources/llvm-project/clang/test/CodeGenCXX/thunks.cpp`
Primary thunk test matrix covering non-virtual, virtual, covariant-return, variadic, cloned vs musttail thunks, visibility, linkage, debug-info cleanliness, Itanium vs MS ABI, and optimized vs nonoptimized emission. The important symbols are the mangled thunk names (`_ZTh...`, `_ZTc...`, `_ZTv...`) and the checks for precise pointer adjustments and return adjustments. This is central ABI/test infrastructure for any change to thunk generation.

## `sources/llvm-project/clang/test/CodeGenCXX/tls-init-funcs.cpp`
Tests emission of TLS wrappers and init functions for plain TLS globals, TLS variable templates, inline TLS locals, and external TLS references on Darwin and MinGW. `@_ZTW...` wrappers, `cxx_fast_tlscc`, and `_tlv_atexit` are the key integration points. Risk areas are wrapper linkage/comdat rules and platform-specific TLS calling conventions.

## `sources/llvm-project/clang/test/CodeGenCXX/tmp-md-nodes1.cpp`
Debug-info regression for thunk cloning: the original DISubprogram should retain a non-empty `retainedNodes` list while the cloned thunk gets an empty list. The functional behavior is just emitting the varargs thunk for `CharlieImpl::bravo(...)`; the real target is metadata correctness without assertions.

## `sources/llvm-project/clang/test/CodeGenCXX/tmp-md-nodes2.cpp`
Same retained-node cloning issue as the previous file, using a different class hierarchy and varargs virtual override. It confirms the metadata fix is not pattern-specific.

## `sources/llvm-project/clang/test/CodeGenCXX/tmp-md-nodes3.cpp`
Checks that creating a varargs thunk by cloning a function with unresolved local DI types does not crash and still produces verifiable DWARF. The local incomplete enum/class declarations inside `CBdVfsImpl::ReqCacheHint` are the point of the regression.

## `sources/llvm-project/clang/test/CodeGenCXX/trap-fnattr.cpp`
Verifies `-ftrap-function=mytrap` adds the `"trap-func-name"` attribute to emitted `llvm.trap` and `llvm.ubsantrap` calls, but not when the option is absent. The file covers both explicit `__builtin_trap` and trapv overflow lowering. This is small but relevant to downstream trap lowering and tooling that inspects call attributes.

## `sources/llvm-project/clang/test/CodeGenCXX/trivial-auto-var-init-attribute.cpp`
Tests that `[[clang::uninitialized]]` and `#pragma clang attribute` opt-outs suppress trivial automatic variable initialization even when global mode is `zero` or `pattern`. The check relies on absence of init-related annotations around local allocas. This guards the contract that explicit opt-out beats the global hardening setting.

## `sources/llvm-project/clang/test/CodeGenCXX/trivial-auto-var-init-skip-scalar-with-nonconst-init.cpp`
Exercises the selective auto-init heuristic: self-referential scalar initializers must still be initialized, ordinary scalar calls should not be, while nonscalars get conservative init. The cases span ints, pointers, GNU statement expressions, lambdas, `_Complex`, and a struct `C`. This is a good study file for the boundary between correctness-driven and redundant hardening stores.

## `sources/llvm-project/clang/test/CodeGenCXX/trivial-auto-var-init.cpp`
Main coverage file for zero/pattern trivial auto-init across locals, `__block` captures, gotos, switches, VLAs, `__builtin_alloca*`, zero-size arrays, and huge arrays. The important dependencies are `llvm.memset`, `llvm.memcpy`, and the `!annotation !{!"auto-init"}` metadata. High-risk areas are control-flow-sensitive insertion points, VLA fill strategy, and respecting the `_uninitialized` builtin variants.

## `sources/llvm-project/clang/test/CodeGenCXX/trivial-constructor-init.cpp`
Checks that trivial/default constructors and static objects produce the right amount of emitted code: no unnecessary global for defaulted `B`, a real global for nontrivial array `c`, and no unwanted out-of-line destructor for `foo<int>`. Useful when touching global initialization elision or defaulted special member emission.

## `sources/llvm-project/clang/test/CodeGenCXX/trivial_abi.cpp`
Large ABI test for `[[trivial_abi]]`, contrasting small and large nontrivial types, interactions with virtual dispatch thunks, parameter passing, return passing, exception cleanup ownership, and nested/member composition. `Small`, `Large`, `Trivial`, `NonTrivial`, and the various `test*` functions are the core. This file is highly ABI-sensitive because a wrong classification changes calling conventions and destruction responsibility.

## `sources/llvm-project/clang/test/CodeGenCXX/try-catch-with-address-space.cpp`
AMDGPU/SPIR-V EH test ensuring catch typeinfo and `llvm.eh.typeid.for` use the correct address-space-cast form for both object and array-reference catches. The visible types are `X` and `char const(&)[4]`. The failure mode is mismatched RTTI address space in generated EH tables/calls.

## `sources/llvm-project/clang/test/CodeGenCXX/try-catch.cpp`
Baseline Itanium try/catch codegen test that a thrown `X` references `_ZTI1X` and a thrown string literal references `_ZTIPKc`, with matching catch forms. Small file, mainly protecting RTTI selection in EH lowering.

## `sources/llvm-project/clang/test/CodeGenCXX/type-aware-allocators.cpp`
Comprehensive C++23/C++26 typed allocation/deallocation test covering free and member typed `operator new/delete`, aligned and sized variants, destroying delete, virtual destructors, inheritance, and default-argument participation in overload resolution. The run matrix toggles `-fsized-deallocation` and `-faligned-allocation`, and the checks inspect both normal delete paths and exceptional cleanup paths after failed construction. This is a key integration file for newer typed-allocation semantics.

## `sources/llvm-project/clang/test/CodeGenCXX/type-aware-coroutines.cpp`
Tests how typed allocation interacts with coroutine promise allocation. `resumable`, `resumable2`, and `resumable3` cover fixed overload sets, variadic forwarding sets, and fallback to ordinary global allocation. High-risk area is choosing the same allocation family for `coro.alloc` and every `coro.free` path (`resume`, `destroy`, cleanup).

## `sources/llvm-project/clang/test/CodeGenCXX/type-aware-new-constexpr.cpp`
Checks that typed `operator new/delete` participate correctly in constexpr evaluation and still produce the expected runtime IR when `doSomething()` is emitted as a normal function. The template `Tag<...>` uses the constexpr result to prove compile-time evaluation, while `main()` forces a runtime call. This bridges constant evaluation and typed-allocation codegen.

## `sources/llvm-project/clang/test/CodeGenCXX/type-aware-placement-operators.cpp`
Exercises typed placement `new`/matching `delete` with extra `Context&`, free vs member forms, and explicit alignment arguments. The key risk is exceptional cleanup selecting the wrong matching delete signature after construction failure, especially when both contextful and contextless typed deletes exist.

## `sources/llvm-project/clang/test/CodeGenCXX/type-cache-2.cpp`
MSVC-type-cache regression where a braced temporary `z{}` is passed to a static member function. The check is simply that the call to `z::dc(z)` is generated correctly; this protects against stale cached LLVM type state in MS ABI lowering.

## `sources/llvm-project/clang/test/CodeGenCXX/type-cache-3.cpp`
Similar MSVC type-cache regression, but with an inline-defined static function and a function-pointer member in `z`. It checks both the call site and that the callee stores the incoming aggregate as expected, catching type-cache inconsistencies in aggregate-by-value handling.

## `sources/llvm-project/clang/test/CodeGenCXX/type-cache.cpp`
Minimal MSVC type-cache regression for a function returning struct `z` by value and then being called from `g()`. The value is purely “emit the correct call, don’t confuse the cached function type.”

## `sources/llvm-project/clang/test/CodeGenCXX/type-metadata-memfun.cpp`
Under LTO and hidden visibility, only the hidden non-virtual member function `S1::f` should get `!type` metadata for its member-function-pointer type. `S2::f` is public via `lto_visibility_public`, and constructors/destructors are explicitly not the target here. The risk is over-annotating or missing member-function type metadata used by CFI/whole-program analysis.

## `sources/llvm-project/clang/test/CodeGenCXX/type-metadata-thinlto.cpp`
Checks that with split ThinLTO units, the extracted module still contains a `linkonce_odr` vtable for `A`. The `LTOUNIT` bitcode-analyzer check also validates the LTO unit flag state. This is pipeline coverage for split-unit ThinLTO setup.

## `sources/llvm-project/clang/test/CodeGenCXX/type-metadata.cpp`
This is the major CFI/whole-program-vtables/type-metadata matrix for Itanium and MS ABI, with and without relative vtables, with and without diagnostics, plus a profile-instrumentation mode that should still annotate vtables. It checks precise `!type` offsets on vtables and construction vtables, `llvm.type.test` vs `llvm.public.type.test`, `llvm.type.checked.load`, sanitizer failure paths, and local-class cases. High-risk integration areas are metadata offset calculations, visibility-based choice of public/private type tests, diagnostic payload emission, and keeping layout-consistent metadata across ABIs and relative-vtable mode.

## `sources/llvm-project/clang/test/CodeGenCXX/type-traits.cpp`
Sanity test that builtin type traits `__is_pod` and `__is_trivially_constructible` compile and codegen without diagnostics. Its role is simply to keep these builtins from regressing in CodeGen entry paths.
