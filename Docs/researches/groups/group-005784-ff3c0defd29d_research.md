## `sources/llvm-project/clang/test/CodeGenCXX/cxx1y-init-captures.cpp`
Purpose: regression test for C++14 lambda init-capture lowering, especially ctor/dtor sequencing and nested capture semantics. Important symbols are `S`, `f/g/h`, `init_capture_dtors`, and `global_lambda`; the `CHECK` blocks verify closure field stores, nested lambda capture-by-ref vs capture-by-copy, and that init-capture temporaries are not split into separate full-expressions. Integration/risk: this is tightly coupled to Clang lambda ABI/mangling and cleanup emission, so layout or lifetime changes can break many checks.

## `sources/llvm-project/clang/test/CodeGenCXX/cxx1y-initializer-aggregate.cpp`
Purpose: validates C++14 aggregate/member-initializer codegen for globals and unions, including designated-style aggregate pieces, default member initializers, and dynamic initialization. Key types are `A`, `B`, `C`; checks distinguish constant initializers (`@b`, `@z`, `@n`) from runtime initialization of `a`, `c`, `x`, and `y`. Risk/study note: this file is sensitive to object layout offsets, union active-member selection, and whether initialization gets folded statically or emitted as runtime stores/calls.

## `sources/llvm-project/clang/test/CodeGenCXX/cxx1y-sized-deallocation.cpp`
Purpose: checks when sized global/class delete overloads are selected in C++11 with `-fsized-deallocation` and in C++14 by default. Important symbols are template `del<T>()`, classes `A`..`F`, and the `CHECK`/`CHECK-UNSIZED` prefixes asserting calls to `_ZdlPvm`, `_ZdaPvm`, or unsized/class-specific forms. Integration role: this exercises delete-expression semantic selection plus ABI-visible call signatures; risks are size computation for arrays, virtual dtor paths, and interaction with class-local delete overloads.

## `sources/llvm-project/clang/test/CodeGenCXX/cxx1y-variable-template-linkage.cpp`
Purpose: verifies linkage of variable template specializations, especially when instantiated on a local type. Important symbols are variable templates `x/y/z/t`, local `Foo` inside `foo()`, and two compile modes with and without exceptions; checks ensure local-type specializations become `internal` rather than `linkonce_odr`, while `static` and `const` affect linkage as expected. Risk: this is mostly about ODR/linkage correctness and is brittle to mangling/linkage policy changes around local types.

## `sources/llvm-project/clang/test/CodeGenCXX/cxx1y-variable-template.cpp`
Purpose: exercises codegen for variable templates, nested static data members, guarded initialization, and thread-local instantiations. Important symbols include `extern_redecl`, `Outer<T>::Inner<U>::arr<V>`, namespace regressions `GH140622`, `PR35456`, and `PR42111`; checks cover linkage kinds, guard variables, and TLS wrapper/init code. Study note: useful for understanding how template variable instantiation interacts with ODR, dynamic initialization, and TLS guard lowering.

## `sources/llvm-project/clang/test/CodeGenCXX/cxx1z-aligned-allocation.cpp`
Purpose: broad C++17 aligned allocation/deallocation coverage across global, class-specific, placement, variadic, sized, array, and MS ABI cases. Important symbols are overaligned classes `A`..`G`, placement tag `Q`, `UNALIGNED` mode, and `CHECK` variants asserting aligned `new`/`delete` manglings and whether cookies/sizes are passed. Risk: extremely ABI-sensitive; array cookie handling, matching placement delete, and aligned overload preference are common regression points.

## `sources/llvm-project/clang/test/CodeGenCXX/cxx1z-class-deduction.cpp`
Purpose: tests class template argument deduction and deduction-guide-driven constructor selection in emitted IR names. Important symbols are `A` with guides, imported `B`, nested `X::C`, and templates `g/h/i`; checks mostly assert mangled names proving deduction happened through guides and dependent contexts. Integration role: small but important coverage for semantic deduction feeding CodeGen’s chosen constructor instantiations.

## `sources/llvm-project/clang/test/CodeGenCXX/cxx1z-constexpr-if.cpp`
Purpose: ensures `if constexpr` discards dead branches before IR emission, including in block literals. Important symbols are `should_be_used_*`, `should_not_be_used`, `A::operator bool`, and `BlockThisCapture::S::m`; checks confirm only live calls appear and that block capture code for `b=false` keeps only `foo()`. Risk/study note: this is a front-end constant-evaluation pruning test, not runtime branch optimization.

## `sources/llvm-project/clang/test/CodeGenCXX/cxx1z-copy-omission.cpp`
Purpose: validates guaranteed copy elision in C++17 and the remaining ABI behavior for trivial vs non-trivial aggregates. Important symbols are `A`, `B`, functions `g/h/i/j`, and checks around `sret`, absence of extra allocas/calls, and register passing for trivial `B`. Risk: sensitive to temporary materialization rules, destructor placement, and the special-case ABI for trivially copyable objects.

## `sources/llvm-project/clang/test/CodeGenCXX/cxx1z-decomposition.cpp`
Purpose: covers structured bindings for aggregates, tuple-like types, arrays, vectors, complex numbers, statics, globals, and bitfields. Important symbols are `A/B/C/D/E`, `get<N>(B)`, global bindings like `a1/a2`, and functions `test_globals`, `test_locals`, `test_bitfield`, `test_static_*`; checks assert backing storage layout, reference indirection, guard variables, and cleanup/atexit paths. Risk: this is one of the denser lowering tests because structured bindings desugar differently by source kind.

## `sources/llvm-project/clang/test/CodeGenCXX/cxx1z-eval-order.cpp`
Purpose: checks C++17 sequencing rules across postfix calls, member access, subscripting, new-expressions, `.*`/`->*`, assignments, shifts, comma, and `&&`/`||`. Important symbols are helper factories `make_a/b/c`, overloaded operators on `A/B/C`, and target-specific `CHECK-ITANIUM` vs `CHECK-WINDOWS` expectations. Study note: the file’s value is in relative call ordering, not result values; several comments document known ABI limitations on Windows destructor order.

## `sources/llvm-project/clang/test/CodeGenCXX/cxx1z-fold-expression.cpp`
Purpose: verifies mangling and instantiation of fold expressions, including alias templates and mixed packs. Important symbols are `foldr/foldl/foldr1/foldl1`, `Partial`, alias templates `Fold*`, and template `f()` with `(n = ... = N)`; checks target mangled names proving fold ASTs lower correctly. Risk is mostly name mangling/canonicalization rather than runtime code shape.

## `sources/llvm-project/clang/test/CodeGenCXX/cxx1z-init-statement.cpp`
Purpose: tests IR lowering of C++17 init-statements in `if` and `switch`. Important symbols are `f/f1/f2/g/g1/g2` and the `typedef int T`; checks show init objects/temporaries are emitted before the condition/switch expression and scoped correctly. Integration role: simple front-end lowering coverage for a syntax feature that changes local lifetime and statement shape.

## `sources/llvm-project/clang/test/CodeGenCXX/cxx1z-initializer-aggregate.cpp`
Purpose: covers C++17 aggregate initialization with bases, default member initializers, exceptions, and instantiated variable templates. Important symbols are namespaces `Constant`, `Dynamic`, `Instantiated1`, `Instantiated2`; checks distinguish constant global layout from dynamic init with unwind cleanups and `__cxa_atexit` registration. Risk: base packing into tail padding, init order, and EH cleanup sequencing are the fragile parts.

## `sources/llvm-project/clang/test/CodeGenCXX/cxx1z-inline-variables.cpp`
Purpose: validates C++17 inline variables, inline static data members, compatibility redeclarations, and inline variable-template initialization. Important symbols include `InlineAuto`, `PartialInlineAuto`, `compat`, `X<T>`, `Y<int>`, `b`, and variable template `d<T>`; checks focus on `linkonce_odr` vs `weak_odr`, COMDAT/guards, and dynamic init emission. Study note: this is a linkage-and-init-policy test more than a runtime behavior test.

## `sources/llvm-project/clang/test/CodeGenCXX/cxx1z-lambda-star-this.cpp`
Purpose: verifies `[*this]` capture copies the full object while `[this]` stores a pointer, under MSVC mangling. Important symbols are `A::foo`, `B::bar`, and namespace globals forcing codegen; checks inspect closure type fields and the actual memcpy/store into the lambda object. Risk: closure layout and capture lowering are ABI-visible here.

## `sources/llvm-project/clang/test/CodeGenCXX/cxx1z-noexcept-function-type.cpp`
Purpose: tiny regression ensuring the builtins `__builtin_operator_new/delete` still lower to ordinary allocation/deallocation entry points with C++17 noexcept function types in play. Important symbols are `builtin_new` and `builtin_delete`; checks only assert calls to `_Znwm` and `_ZdlPv`. Integration role: smoke test against front-end crashes/mis-resolution.

## `sources/llvm-project/clang/test/CodeGenCXX/cxx20-consteval-crash.cpp`
Purpose: crash/regression coverage for several consteval cases: reference-returning constevals, prvalue elision, inline UDLs, virtual consteval methods, defaulted consteval ctors, and non-emission of immediate functions. Important namespaces are `PR50787`, `PR51484`, `Issue54578`, `Issue55065`, `GH60166`, `GH61142`; checks mostly assert absence of emitted consteval bodies and constant-folded runtime IR. Study note: this is a front-end constant-evaluation stability file, not a full semantic spec test.

## `sources/llvm-project/clang/test/CodeGenCXX/cxx20-decomposition.cpp`
Purpose: ensures structured bindings captured by lambdas in C++20 use the binding’s representation correctly. Important symbols are `S`, `f()`, and the synthesized lambda type; checks prove `i` is captured as a pointer/ref and `j` by value, then loaded accordingly in `operator()`. Risk: this is a focused ABI/layout test for structured-binding capture lowering.

## `sources/llvm-project/clang/test/CodeGenCXX/cxx20-module-decomp-1.cpp`
Purpose: tests mangling/linkage of exported and non-exported structured bindings in a named module. Important symbols are module `Foo`, `ary`, exported binding `[a, b]`, namespace `N` bindings, and the static used binding `[e, f]`; checks assert module-aware symbol names. Risk: module linkage categories and mangling policy changes will break this quickly.

## `sources/llvm-project/clang/test/CodeGenCXX/cxx20-module-impl-1a.cpp`
Purpose: verifies symbol mangling for definitions in a module implementation unit imported from a compiled interface. Important symbols are module `Foo` and functions `Exported`, `Module`, `Module2`; checks assert `_ZW3Foo...` naming. Integration role: simple module-name mangling coverage.

## `sources/llvm-project/clang/test/CodeGenCXX/cxx20-module-initializer-pacbti.cpp`
Purpose: ensures synthesized module initializer functions inherit PAC/BTI target attributes on ARM/AArch64. Important configuration is the `thumbv8.1m` and `aarch64` RUN lines with `+pacbti`, return-signing, and branch-target-enforcement flags; the checked symbol is `_ZGIW3foo`. Risk: this is target-attribute propagation coverage for generated init code, not ordinary function emission.

## `sources/llvm-project/clang/test/CodeGenCXX/cxx20-module-part-1a.cpp`
Purpose: verifies mangling of an exported function from a module partition interface. Important symbols are `export module Foo:inter` and `Frob()`, checked as `_ZW3Foo4Frobv`. Integration role: partition name should not leak into the symbol beyond the owning module’s external ABI.

## `sources/llvm-project/clang/test/CodeGenCXX/cxx20-module-part-1b.cpp`
Purpose: same pattern as the previous file but for a different partition unit, `Foo:impl`. The key symbol is `Quux()`, and the check ensures normal module function mangling rather than partition-specific spelling. Risk is mostly in module partition linkage handling.

## `sources/llvm-project/clang/test/CodeGenCXX/cxx20-module-part-1c.cpp`
Purpose: integration test for importing module partitions and calling their exported/internal functions from the primary module interface. Important symbols are `Frob`, `Quux`, and `Wrap`; checks assert calls resolve to the module-mangled functions from the compiled partition PCMs. Study note: this verifies end-to-end partition consumption rather than just symbol spelling.

## `sources/llvm-project/clang/test/CodeGenCXX/cxx20-module-std-subst-2b.cpp`
Purpose: checks standard-substitution mangling inside a named module when `std::char_traits` is declared in module scope rather than global module. Important symbols are imported `RenameString`, local `namespace std { char_traits }`, and `f(str<char, std::char_traits<char>>& )`; check expects `Sb`, not `Ss`, substitution. Risk: this is pure ABI mangling policy.

## `sources/llvm-project/clang/test/CodeGenCXX/cxx20-module-std-subst-2c.cpp`
Purpose: complement to the previous test where `std::char_traits` comes from the global module fragment. Important symbols are module `Bar`, imported `RenameString`, and `g(...)`; the check expects `Ss` substitution. Integration role: validates module-aware distinction between global-module and named-module `std`.

## `sources/llvm-project/clang/test/CodeGenCXX/cxx20-p0388-unbound-ary.cpp`
Purpose: tests C++20 conversions/bindings to unbounded arrays, including lambdas and constexpr rvalue array references. Important symbols are namespace `One`, `frob1/frob2/foo`, and `gh151716`; checks ensure array references decay/bind without extra wrapper code and that constexpr evaluation of temporary arrays reduces to constants. Risk: array type canonicalization and lifetime treatment are the main subtleties.

## `sources/llvm-project/clang/test/CodeGenCXX/cxx20-unevaluated-lambda-crash.cpp`
Purpose: regression for an unevaluated lambda used as a non-type template argument. Important symbols are `Issue57960::F`, `E<D>()`, and static `f = E<int>()`; the only check is successful emission of the instantiated helper symbol. Study note: this is crash coverage, so absence of complex checks is intentional.

## `sources/llvm-project/clang/test/CodeGenCXX/cxx23-assume.cpp`
Purpose: verifies lowering of `[[assume]]` to `llvm.assume` and suppression when assumptions are disabled or have side effects. Important symbols are `g`, template `f2<T>`, `f()`, and the `DISABLED` prefix; checks cover constant assumptions, value-dependent assumptions, and template instantiations for `int` and `double`. Risk: IR should preserve only side-effect-free assumptions, so constant-folding boundaries matter.

## `sources/llvm-project/clang/test/CodeGenCXX/cxx23-p2280r4.cpp`
Purpose: regression for reference binding/codegen in aggregate initialization and auto references across C++17/20/23. Important symbols are external refs `s` and `x`, `test()`, `ff()`, structs `A` and `B`, and `f()` returning a `B` filled with repeated references. Integration role: ensures the same IR pattern is emitted across language modes for these reference-propagation cases.

## `sources/llvm-project/clang/test/CodeGenCXX/cxx2a-compare.cpp`
Purpose: tests lowering of `<=>` for signed, unsigned, floating, pointer, constant, and enum operands using libc++ comparison category types. Important symbols are `test_signed`, `test_unsigned`, `float_test`, `ptr_test`, `test_constant`, and `unscoped_enum_test`; checks inspect the exact compare/select/store sequences into `strong_ordering` or `partial_ordering`. Risk: very ABI- and constant-folding-sensitive, especially around category object layout and enum promotion.

## `sources/llvm-project/clang/test/CodeGenCXX/cxx2a-consteval.cpp`
Purpose: large consteval lowering suite covering immediate function non-emission, constant folding into locals/globals, references/pointers/rvalue refs, aggregates, constructors, user conversions, virtual bases, void immediate calls, and several regressions. Important symbols span `ret7`, `retI`, `retAgg`, `AggCtor`, `UserConv`, `virt::c`, `GH82154`, `GH93040`, with `EVAL` vs `EXPR` modes comparing true consteval against `#define consteval ""`. Study note: this is the main reference file for how Clang erases immediate calls from IR while still materializing their results correctly.

## `sources/llvm-project/clang/test/CodeGenCXX/cxx2a-destroying-delete.cpp`
Purpose: exhaustive coverage of C++20 destroying delete, including class/global delete, virtual dtors, base adjustments, aligned+sized destroying delete, constructor-failure cleanup, and deep MS ABI differences. Important symbols are classes `A`..`K`, `G/H/I`, `delete_*` helpers, and ABI/version prefixes `CLANG21/22`; checks assert whether destructor or delete is responsible for teardown and what adjusted pointer/size/alignment is passed. Risk: among the most ABI-fragile tests in this subset because it mixes delete selection, inheritance layout, and target-specific deleting-dtor conventions.

## `sources/llvm-project/clang/test/CodeGenCXX/cxx2a-init-statement.cpp`
Purpose: checks C++20 `for` range-init-statement lowering with an array initializer. Important symbols are `f()` and the constant `@__const._Z1fv.arr`; checks ensure the init array is materialized before the range-for loop machinery. Integration role: narrow syntax-lowering coverage.

## `sources/llvm-project/clang/test/CodeGenCXX/cxx2a-left-shift.cpp`
Purpose: verifies updated C++20 left-shift semantics and UBSan instrumentation. Important symbols are `lsh_overflow`, sanitizer flags, and `CHECK` vs `SANITIZED`; checks ensure only RHS bounds are checked and plain IR does not mark the shift `nsw/nuw`. Risk: compiler optimizations around shift flags can invalidate this if semantics are mis-modeled.

## `sources/llvm-project/clang/test/CodeGenCXX/cxx2a-thread-local-constinit.cpp`
Purpose: validates TLS definitions, wrappers, and initialization behavior for `thread_local constinit` across Linux and Darwin. Important symbols are `a`..`f`, `e2`, `nd`, `get_*` accessors, `__tls_init`, and wrapper symbols like `_ZTW1a`; checks distinguish when a wrapper call is mandatory versus direct `llvm.threadlocal.address`, and when TLS dtors/atexit are registered. Study note: this is a key test for platform-specific TLS ABI and the effect of `constinit` on speculative wrapper emission.

## `sources/llvm-project/clang/test/CodeGenCXX/cxx2a-three-way-comparison.cpp`
Purpose: tests operator `<=>` codegen/mangling for defaulted comparison operators and built-in comparisons, including vtable slot placement on Itanium. Important symbols are `Primary`, `X`, `Y`, `A::operator<=>`, free `operator<=>`, `f`, and `builtin_cmp`; checks cover mangled spellings, vtable entry order, and builtin compare lowering. Risk: mixes semantic operator generation with ABI layout, so both front-end and Itanium ABI changes matter.

## `sources/llvm-project/clang/test/CodeGenCXX/cxx2b-consteval-if.cpp`
Purpose: verifies `if consteval` / `if !consteval` branch pruning in emitted IR. Important symbols are `f`, `g`, and `GH55638::is_constant_evaluated/test`; checks ensure only runtime branches survive and constant-evaluated branches do not emit calls. Integration role: immediate-branch selection coverage similar to `if constexpr`, but specifically for C++23 consteval-if semantics.

## `sources/llvm-project/clang/test/CodeGenCXX/cxx2b-deducing-this-cc.cpp`
Purpose: checks calling-convention selection for explicit object parameter member functions on i386 MSVC. Important symbols are `CC::T::g/h/i`, static `f`, and callers `a/b/c/d`; checks confirm `__cdecl`, `__thiscall`, and default conventions map to the expected manglings/call convs. Risk: ABI-sensitive and specific to explicit-object-parameter lowering.

## `sources/llvm-project/clang/test/CodeGenCXX/cxx2b-deducing-this.cpp`
Purpose: broad deducing-`this` coverage for ordinary methods, lambdas by value/ref, function pointers, temporaries, recursive self-calls, overload sets, captured `*this`, and several crash regressions. Important symbols include `TrivialStruct::explicit_object_function`, `test_lambda*`, `TestPointer::f`, `MaterializedTemporary::foo`, namespaces `GH86399`, `GH87210`, `P2797`, and `GH154054`. Study note: this file is the main behavior reference for explicit object parameter lowering, lambda closure ABI, and recursive `self` handling.

## `sources/llvm-project/clang/test/CodeGenCXX/cxx2b-mangle-deducing-this.cpp`
Purpose: focused mangling test for explicit object parameter member functions across access levels and overload sets. Important symbols are `S::a`..`i`, `test()`, and `StaticAndExplicit::f`; checks confirm calls use `_ZNH...` manglings for explicit-object members while static overloads keep ordinary member names. Risk: purely ABI naming, so small mangler changes will ripple here.

## `sources/llvm-project/clang/test/CodeGenCXX/cxx2b-static-call-operator.cpp`
Purpose: validates C++23 static call operators on classes and lambdas, plus constexpr/consteval and dependent cases. Important symbols are `Functor`, `GetALambda`, `FunctorConsteval/Constexpr`, `DepFunctor`, `dep_lambda*`, and `__unique`; checks ensure calls resolve as plain static function calls regardless of object syntax. Study note: good reference for how object syntax is desugared away when the call operator is static.

## `sources/llvm-project/clang/test/CodeGenCXX/cxx2b-static-subscript-operator.cpp`
Purpose: companion test for static `operator[]`. Important symbols are `Functor`, `FunctorConsteval/Constexpr`, `DepFunctor`, and callers using object, temporary, qualified, and returned-object syntax; checks confirm all lower to direct static calls. Risk is mostly overload resolution and syntax desugaring, not complex IR shape.

## `sources/llvm-project/clang/test/CodeGenCXX/cxx2c-consteval-propagate.cpp`
Purpose: regression ensuring a consteval default member initializer is propagated as a constant into a non-constexpr constructor body without emitting runtime side effects. Important symbols are `GH63742::f`, `SS::x`, and `SS::SS()`; check confirms only `store i32 42` appears. Integration role: immediate-evaluation propagation smoke test.

## `sources/llvm-project/clang/test/CodeGenCXX/cxx2c-decomposition.cpp`
Purpose: tests C++26 structured binding packs (`...an`, `...bn`) for aggregate and tuple-like decomposition. Important symbols are `big_test<T>()`, labels `A:`/`B:`, `make<A/B>()`, and pack element accesses like `an...[0]` and `bn...[0]`; checks assert bitfield write lowering and tuple-like second binding indirection. Risk: early-feature lowering is likely to move as the implementation matures.

## `sources/llvm-project/clang/test/CodeGenCXX/cxx2c-trivially-relocatable.cpp`
Purpose: verifies `__builtin_trivially_relocate` lowers to `llvm.memmove` with correct byte counts. Important symbols are `S` and `test(source,dest,count)`; checks cover constant count `1` and variable `count * sizeof(S)`. Integration role: binary-tooling relevant because it maps a language builtin straight to an IR intrinsic.

## `sources/llvm-project/clang/test/CodeGenCXX/datasizeof.cpp`
Purpose: regression for `__datasizeof` side effects and size computation. Important symbol is `test(int)` using `__datasizeof(int[i++])`; checks ensure `i++` still occurs and size multiplication uses the pre-increment value. Study note: this is a tiny front-end semantic correctness test.

## `sources/llvm-project/clang/test/CodeGenCXX/dead-on-return-deleting-destructor.cpp`
Purpose: checks deleting destructors are not annotated `dead_on_return`. Important symbol is `Foo::~Foo()` checked on the `D0` entry point. Integration role: attribute correctness for lifetime-based optimization.

## `sources/llvm-project/clang/test/CodeGenCXX/decl-ref-inheritance.cpp`
Purpose: tests member access codegen through dependent base classes and qualified member references. Important symbols are `baz::get`, `k<f>::l`, and `Subclass<Base>::func`; checks assert GEPs are formed directly against the inherited base layout. Risk: dependent-base lookup must still produce the right base subobject offset in IR.

## `sources/llvm-project/clang/test/CodeGenCXX/decl-ref-init.cpp`
Purpose: ensures reference initialization selects the lvalue conversion operator path. Important symbols are `B::operator A&`, `D::operator A`, functions `f/d`, and `main`; checks confirm both `const A&` initializations call `B::operator A&`. Study note: this is about conversion-sequence ranking, with IR used as the observable result.

## `sources/llvm-project/clang/test/CodeGenCXX/default-arg-temps.cpp`
Purpose: covers temporary lifetime around default arguments in functions, constructors, arrays, delegating member initialization, and templates. Important symbols are `T`, `f`, `X`, namespaces `test1`/`test2`, and checks that ctor-call/dtor-call pairs wrap each default argument use. Risk: cleanup ordering is the key behavior; this file is good for studying how Clang scopes temporaries created for omitted arguments.

## `sources/llvm-project/clang/test/CodeGenCXX/default-arguments-with-immediate.cpp`
Purpose: verifies default arguments and default member initializers that include consteval pieces still emit only the non-immediate runtime parts. Important symbols are `immediate`, `ext`, `not_immediate`, `A::a`, `f`, and `never_referenced`; checks confirm `ext()`/`not_immediate()` are emitted when used, while unused non-immediate helpers stay un-emitted. Integration role: combines default-argument instantiation with immediate evaluation pruning.

## `sources/llvm-project/clang/test/CodeGenCXX/default-arguments.cpp`
Purpose: general default-argument codegen coverage, including namespace friend defaults, constructor defaults, arrays/new[] of objects with defaulted ctor args, and merged declarations. Important symbols are `PR5484::f`, `GH113324::f`, classes `A1/A2/B/C`, and `g4`; checks emphasize temporary creation/destruction and final default argument selection across redeclarations. Risk: declaration-merging rules and cleanup order are the fragile pieces.

## `sources/llvm-project/clang/test/CodeGenCXX/default-constructor-default-argument.cpp`
Purpose: checks that a derived class default constructor invokes a base constructor with its default parameter. Important symbols are `A(int x = 2)`, `B : A`, and global `B x`; the check is a single call to `A::A(int)`. Integration role: tiny ctor-synthesis regression.

## `sources/llvm-project/clang/test/CodeGenCXX/default-constructor-for-members.cpp`
Purpose: ensures default construction of a class member object emits the member’s constructor call. Important symbols are `S`, `M`, and `main`; check looks for `S::S()`. Study note: very small baseline member-construction test.

## `sources/llvm-project/clang/test/CodeGenCXX/default-constructor-template-member.cpp`
Purpose: checks synthesized default constructor of a class with a templated member object. Important symbols are `A<T>`, `B { A<int> x; }`, and `a()`; checks ensure `B::B()` is emitted and calls `A<int>::A()`. Integration role: template-member construction smoke test.

## `sources/llvm-project/clang/test/CodeGenCXX/default-destructor-nested.cpp`
Purpose: crash-only coverage for a nested private class with an implicitly generated destructor chain. Important symbols are `A`, `B::C`, and `B::C::C()`. There are no FileCheck assertions; success is “emit LLVM only without crashing.”

## `sources/llvm-project/clang/test/CodeGenCXX/default_calling_conv.cpp`
Purpose: validates `-fdefault-calling-conv` and related target options across x86, Windows entry points, explicit attributes, lambdas, members, variadics, and m68k `rtdcall`. Important symbols are `test1`..`test7`, class `A::test_member`, `main/wmain/WinMain/wWinMain/DllMain`, and multiple check prefixes keyed by target/flag combination. Risk: entirely ABI-driven; variadic exceptions and Windows special-entry-point conventions are the interesting edge cases.

## `sources/llvm-project/clang/test/CodeGenCXX/defaulted_equality_ignore_unnamed_bitfields.cpp`
Purpose: ensures defaulted `operator==` ignores unnamed bitfields and only compares named storage bits. Important symbols are `A`, `B`, and their defaulted friend equality operators; checks mask out just the named bitfield bits before comparison. Study note: this is a semantic-desugaring correctness test with ABI-visible bit extraction.

## `sources/llvm-project/clang/test/CodeGenCXX/deferred-global-init.cpp`
Purpose: tests deferred dynamic initialization of a local-linkage global initialized from an external symbol. Important symbols are `foo`, static `a`, `bar()`, `__cxx_global_var_init`, and `_GLOBAL__sub_I...`; checks confirm `a` starts as `null` and is filled in global init code. Integration role: global-init scheduling smoke test.

## `sources/llvm-project/clang/test/CodeGenCXX/delayed-template-parsing.cpp`
Purpose: regression for MS delayed template parsing with an explicit in-class specialization. Important symbols are `ClassScopeSpecialization::Type::Foo<0>()` and caller `call()`, checked under 32/64-bit Windows. Risk: mostly parser/sema interaction, with IR used to prove the specialized member template body was instantiated correctly.

## `sources/llvm-project/clang/test/CodeGenCXX/delete-two-arg.cpp`
Purpose: checks selection and size passing for two-argument `operator delete`/`delete[]`, including array cookies even when allocation is global. Important symbols are `test1::A`, `test2::A`, `test3::A/B`, and the `test` helpers; checks assert sized delete calls and cookie math. Study note: good companion to other delete tests for older sized-delete semantics.

## `sources/llvm-project/clang/test/CodeGenCXX/delete.cpp`
Purpose: broad baseline delete-expression coverage for POD/non-POD objects, arrays, virtual destructors, global `::delete`, incomplete types, and size-optimized codegen. Important symbols span `t1/t3/t4`, `test0`..`test5`, class `X`, and array delete helpers; checks inspect null guards, destructor loops, cookie math, and global vs class delete selection. Risk: this file is central for delete lowering and very sensitive to optimizer-facing changes like branch omission under `-Oz`.

## `sources/llvm-project/clang/test/CodeGenCXX/dependent-type-member-pointer.cpp`
Purpose: crash/regression test for forming a dependent pointer-to-member inside a class template. Important symbols are `contentmap<T>::InitDataMap`, `InitMember`, and `SizeHolder`; there are no IR checks, only “verify no diagnostics.” Integration role: parser/sema/codegen stability for dependent member-pointer expressions.

## `sources/llvm-project/clang/test/CodeGenCXX/dereferenceable.cpp`
Purpose: checks `dereferenceable`/`nonnull` parameter and return attributes for references to non-virtual vs virtual-derived classes. Important symbols are `A`, `B`, `C`, and overloaded `f(B&)` / `f(C&)`; checks expect `dereferenceable(24)` for `B` and only `dereferenceable(8)` for `C` due to virtual-base uncertainty. Study note: this is an optimization-contract test tied to object layout knowledge.

## `sources/llvm-project/clang/test/CodeGenCXX/derived-cast.cpp`
Purpose: regression for static downcast from a secondary base pointer to the most-derived object. Important symbols are `A`, `B::getAsA`, `X : A, B`; check asserts a negative GEP offset is used to recover the enclosing `X` from `B*`. Risk: multiple-inheritance offset math is the whole point.

## `sources/llvm-project/clang/test/CodeGenCXX/derived-to-base-conv.cpp`
Purpose: tests derived-to-base conversions through copy construction, user conversions, and empty virtual bases. Important symbols are `X`, `test0`, `Derived/Base/Root`, `test1`, and `Test2b`; checks ensure the correct conversion operator is chosen, avoid spurious `Base::operator Derived&`, and reduce an empty virtual-base cast at offset zero to a plain pointer copy. Integration role: combines conversion ranking with physical base adjustment.

## `sources/llvm-project/clang/test/CodeGenCXX/derived-to-base.cpp`
Purpose: baseline derived/base pointer/reference conversions, including downcasts, rvalue aggregate conversions, and volatile preservation. Important symbols are `A/B`, functions `f`, `PR5965::f`, `test3::foo`, and `PR127683::Obj`; checks verify simple returns/no branches for zero-offset conversions and preserve `volatile` on base-member access through a derived object. Study note: this is foundational pointer-adjustment coverage.

## `sources/llvm-project/clang/test/CodeGenCXX/derived-to-virtual-base-class-calls-final.cpp`
Purpose: ensures casting a `final` object to a virtual base can be devirtualized without loading a vbptr/vtable for the adjustment. Important symbols are `C`, `D final : virtual C`, and `B& f(D&)`; check specifically forbids a load-based virtual adjustment. Risk: depends on Clang proving the final type statically.

## `sources/llvm-project/clang/test/CodeGenCXX/designated-init.cpp`
Purpose: exercises GNU/C extension style designated initialization in C++ modes, including nested aggregates, unions, bitfields, strings, large arrays, and overlapping padding. Important symbols are globals `b`, `d1`, `d2`, `bitfield`, `string`, `large`, and `overwrite_padding`; checks inspect final constant initializers. Study note: this is a constant-emission test, useful for padding/overwrite behavior.

## `sources/llvm-project/clang/test/CodeGenCXX/destructor-attr.cpp`
Purpose: checks `[[gnu::destructor]]`/`__attribute__((destructor))` registration, including template-dependent priorities. Important symbols are `Foo::foo`, `template_dependent_cxx`, and `template_dependent_nttp`; checks inspect `@llvm.global_dtors` priorities and emitted bodies. Integration role: attribute-to-global-registration lowering.

## `sources/llvm-project/clang/test/CodeGenCXX/destructor-calls.cpp`
Purpose: runtime-oriented source exercising destructor call ordering across inheritance and members. Important symbols are `B/M/P/N/O`, static `val`, and `main`; there are no FileCheck lines, so this is just an emit-only source ensuring complex destructor chains compile. Study note: the printed side effects document expected execution order even though the test does not assert IR.

## `sources/llvm-project/clang/test/CodeGenCXX/destructor-crash.cpp`
Purpose: crash regression for a union member containing a subobject with a destructor, inside a class with a user-declared noexcept destructor. Important symbols are `A`, `B`, `C`, and `C::~C() noexcept`. No checks; successful emission is the goal.

## `sources/llvm-project/clang/test/CodeGenCXX/destructor-dead-on-return.cpp`
Purpose: verifies which destructors receive `dead_on_return` based on layout and optimization settings. Important symbols are `Foo`, `Bar`, `BarInheritsFoo`, `BarVirtualInheritsFoo`, and `Empty`; `CHECK` vs `NO-LIFETIME-DSE` distinguishes attribute emission when lifetime DSE is enabled. Risk: tied to object-size reasoning and optimizer contracts, especially around virtual inheritance where `dead_on_return` is intentionally omitted.

## `sources/llvm-project/clang/test/CodeGenCXX/destructor-exception-spec.cpp`
Purpose: regression against crashes when emitting destructors with exception specs under differing runtime options, including `-fno-use-cxa-atexit` and MS ABI. Important symbols are anonymous-namespace `SchedulePostRATDList` and global `Scheduler`. No FileCheck; success is stable emission.

## `sources/llvm-project/clang/test/CodeGenCXX/destructors.cpp`
Purpose: major destructor lowering suite covering aliases between D1/D2, EH cleanups, base/member teardown order, vbase teardown, deleting destructors, array destruction loops, lifetime-end placement, final-destructor vtable stores, and assorted regressions. Important namespaces are `PR7526`, `test0`..`test11`, `final_dtor`; checks are split across C++03/C++11 and multiple prefixes. Study note: this is one of the best reference files for Itanium destructor entry points and cleanup generation strategy.

## `sources/llvm-project/clang/test/CodeGenCXX/devirtualize-dtor-final.cpp`
Purpose: ensures deletes on `final` or `final`-destructor classes devirtualize to direct destructor calls when legal, but not for pure virtual final destructors. Important symbols are `Test1::A/B/C/D` and functions `foo`, `foo2`, `evil`; checks distinguish direct `D1` calls from preserved virtual dispatch. Risk: the legality hinges on class finality and pure-virtual semantics.

## `sources/llvm-project/clang/test/CodeGenCXX/devirtualize-ms-dtor.cpp`
Purpose: MSVC-specific regression that an explicit destructor call on a `final` class devirtualizes to the complete destructor symbol, not the scalar deleting destructor. Important symbols are `Base`, `Foo final`, and `f(Foo*)`; check expects `??1Foo@@UEAA@XZ`. Integration role: important ABI nuance for MS destructor entry point selection.

## `sources/llvm-project/clang/test/CodeGenCXX/devirtualize-virtual-function-calls-final.cpp`
Purpose: extensive devirtualization coverage for final classes/functions, multiple inheritance, operator calls, destructors, vbase cases, and cases intentionally not devirtualized. Important namespaces are `Test1`..`Test11` and `TestVBase`; checks assert direct calls where Clang can prove the dynamic type and indirect calls where it cannot. Study note: this file documents both implemented and missing devirtualization opportunities.

## `sources/llvm-project/clang/test/CodeGenCXX/devirtualize-virtual-function-calls.cpp`
Purpose: baseline devirtualization tests outside the `final`-heavy cases, including temporaries, named objects, explicit qualification, member pointers, pure virtual exclusions, and subobject accesses. Important symbols are `A/B/D/XD`, `fd`, namespaces `test2`..`test5`; checks compare direct member calls on known objects with preserved virtual dispatch through pointers/references. Risk: relies on precise distinction between static type knowledge and potentially-array-based pointer access.

## `sources/llvm-project/clang/test/CodeGenCXX/discard-name-values.cpp`
Purpose: checks IR readability toggle `-discard-value-names` changes SSA/block naming without changing control flow. Important symbol is `test(bool)` and `branch()`, with `CHECK` and `DISCARDVALUE` prefixes comparing named vs numbered labels/values. Integration role: tooling-facing IR output stability test.

## `sources/llvm-project/clang/test/CodeGenCXX/dllexport-alias.cpp`
Purpose: verifies constructor/destructor aliases still carry `dllexport` on Windows GNU with constructor aliases enabled. Important symbols are `A::A`, `A::~A`, and alias symbols `_ZN1AC1Ev` / `_ZN1AD1Ev`. Risk: export attributes must propagate through alias emission, not just the aliasee.

## `sources/llvm-project/clang/test/CodeGenCXX/dllexport-ctor-closure-nested.cpp`
Purpose: checks emission of exported constructor-closure thunks for a nested exported class whose default argument needs an implicit destructor. Important symbols are `HasDtor`, `HasImplicitDtor1`, and `CtorClosureOuter::CtorClosureInner`; checks look for the exported `??_F...` closure and the helper dtor COMDAT. Integration role: MSVC-specific default-arg thunk/export coverage.

## `sources/llvm-project/clang/test/CodeGenCXX/dllexport-ctor-closure.cpp`
Purpose: broad MSVC ctor-closure export test for inline/out-of-line ctors, templates, nested classes, constexpr defaults, and defaults requiring cleanups. Important symbols are `CtorWithClosure*`, `ClassWithClosure`, `TemplateWithClosure`, `ExportedTemplateWithClosure`, `NestedOuter::NestedInner`, `CtorClosureInline/OutOfLine`, and `ConstexprDefaultArg`; checks assert exported `??_F...` thunks call the real constructors with baked-in default arguments. Risk: default-arg thunk generation is easy to miss for template/nested/exported cases.

## `sources/llvm-project/clang/test/CodeGenCXX/dllexport-dtor-thunks.cpp`
Purpose: tests `dllexport` behavior for destructor definitions vs adjustment thunks on MSVC. Important symbols are `test1::B`, exported classes `A/B/C`, and `C::~C()`; checks require real destructor bodies to be exported while certain thunks remain non-exported. Integration role: Windows symbol-visibility correctness for synthesized destructor entry points.

## `sources/llvm-project/clang/test/CodeGenCXX/dllexport-inherited-ctor.cpp`
Purpose: comprehensive Windows export test for inherited constructors via `using Base::Base`, covering exported/non-exported classes, multilevel inheritance, templates, default args, variadics, callee-cleanup blockers, `-fno-dllexport-inlines`, and constrained constructors/methods. Important symbols are `Child`, `ExportedChild`, `MLChild`, `TplChild`, `DefArgChild`, `MixedDefChild`, `AllDefChild`, `VariadicChild`, `CalleeCleanupChild`, `ConstrainedChild`, `SelectiveChild`, and `MethodChild`; checks assert exactly which inherited ctor thunks are exported per target/ABI. Study note: this file is the main reference for Clang’s policy on when inherited ctor delegation can be emitted as a dllexport-compatible thunk.
