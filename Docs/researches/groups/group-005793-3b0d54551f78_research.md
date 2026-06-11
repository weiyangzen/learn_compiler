## `sources/llvm-project/clang/test/CodeGenCXX/pr18962.cpp`
Regression test for recursive LLVM type lowering on `i686-linux-gnu`: `A::append`, `C::m_group`, and `D : C` force a circular reference while `C` also has distinct base-vs-complete LLVM layouts because of tail padding. It checks `%class.C` versus `%class.C.base` and opaque-pointer use in `A`; study this when touching record layout, base subobject emission, or recursive IR type uniquing.

## `sources/llvm-project/clang/test/CodeGenCXX/pr20719.cpp`
MSVC-mangling test ensuring two lambdas inside `lep()` produce two distinct `H<Fx>` constructor emissions. Key symbols are `H`, `K_void`, `K_int`, and `lep<void>`; risk is conflating closure types during template instantiation or mangling.

## `sources/llvm-project/clang/test/CodeGenCXX/pr20897.cpp`
Checks exported implicit copy constructors for `__declspec(dllexport)` classes with virtual bases on i686 MSVC. `Derived` and `Derived2` validate correct `memcpy` size/offset for bitfields vs array storage; this is an ABI/layout regression guard around synthesized special members and dllstorage.

## `sources/llvm-project/clang/test/CodeGenCXX/pr21989.cpp`
Negative asserts-only test: a `used` member on an unnamed struct should produce diagnostics, not an assertion in CodeGen. Integration role is compiler crash-resilience; the only expected output is “2 errors generated.”

## `sources/llvm-project/clang/test/CodeGenCXX/pr24097.cpp`
Verifies a non-virtual `this`-adjusting thunk for `SyncMessageFilter::Send` is not hidden even under `-fvisibility=hidden`. The important symbol is `_ZThn8_N17SyncMessageFilter4SendEv`; risk is incorrect visibility on generated thunks in multiple inheritance.

## `sources/llvm-project/clang/test/CodeGenCXX/pr27030.cpp`
Tests conversion of `int B::*` to `int A::*` on `i386-pc-win32`, especially null-member `-1` handling and adjustment math. Integration point is member-pointer ABI lowering; risk is breaking sentinel/null semantics during base conversion.

## `sources/llvm-project/clang/test/CodeGenCXX/pr28360.cpp`
Overload-resolution/codegen check for `&A::Foo` selecting `void (A::*)()` and materializing a temporary member-function pointer passed by reference to `Bar`. This guards Win32 member-pointer constant formation and overload disambiguation.

## `sources/llvm-project/clang/test/CodeGenCXX/pr29160.cpp`
Pure compile-time performance regression: the `STAMP` chain creates huge variadic-template instantiations and used to run effectively forever. No IR details matter beyond “must finish”; study this around template instantiation complexity or recursive pack expansion.

## `sources/llvm-project/clang/test/CodeGenCXX/pr30731.cpp`
Minimal `-flto` regression for a class with ordinary and virtual inheritance (`S : A, virtual B, C`) and a virtual call `s->f()`. It mainly protects against crashes or malformed call lowering in LTO mode.

## `sources/llvm-project/clang/test/CodeGenCXX/pr31054.cpp`
Dead-path static local regression: `static A k;` appears after `return`, so CodeGen must not crash or try to emit unreachable init logic. The check only proves `func()` still lowers to a normal `ret void`.

## `sources/llvm-project/clang/test/CodeGenCXX/pr33080.cpp`
Mangling test for `__unaligned` under Itanium ABI with `-fms-extensions`. It covers pointers, refs, memptrs, and template deduction (`fa`..`ja`, `memptr`, `ta`); risk is qualifier loss or wrong mangled spelling on mixed GNU/MS extensions.

## `sources/llvm-project/clang/test/CodeGenCXX/pr34163.cpp`
Debug-info + key-function emission check for `struct X` with inline destructor and out-of-line `key_function`. It verifies both vtable materialization and the emitted key function; useful when changing vtable ownership or debug/type emission order.

## `sources/llvm-project/clang/test/CodeGenCXX/pr40771-ctad-with-lambda-copy-capture.cpp`
Despite the filename, the visible test is about exception-safe global initialization of `T t{R{q}, S{q}}`. It checks temporary construction order, cleanup flags, landingpad paths, and destructor calls; risk is double-destruction or leaked temporaries in aggregate/base initialization with EH enabled.

## `sources/llvm-project/clang/test/CodeGenCXX/pr45964-decomp-transform.cpp`
Structured-binding regression for `auto [b] = a;` where `a` is a global array. CodeGen must materialize a local array copy and loop over elements; study this when changing decomposition declaration lowering for arrays.

## `sources/llvm-project/clang/test/CodeGenCXX/pr47636.cpp`
Covers rvalue references to array temporaries in global, local-static, and `constexpr` contexts. Important symbols are the synthesized `_ZGR...` backing arrays; risk is crashing or emitting wrong lifetime/constant-initializer forms for array prvalues.

## `sources/llvm-project/clang/test/CodeGenCXX/pr54845.cpp`
ABI-alignment regression on i386: placement-new constructing `double` into `double *d` must emit an `align 4` store, not `align 8`. This is a narrow psABI correctness test in constructor/store lowering.

## `sources/llvm-project/clang/test/CodeGenCXX/pr58798.cpp`
Large attribute-propagation test contrasting Clang `__attribute__((pure))` and C++ `noexcept` across forward declarations, definitions, early callers, and late callers. It checks call-site attrs and `call` vs `invoke` behavior; risk is stale prototype attrs, incorrect `nounwind`, or mismatched EH lowering.

## `sources/llvm-project/clang/test/CodeGenCXX/pr9130.cpp`
Ensures inline virtual `nsOggCodecState::StartTime` is still emitted `linkonce_odr` when a derived class defines only its destructor out of line. This protects deferred virtual emission and vtable/key-function interactions.

## `sources/llvm-project/clang/test/CodeGenCXX/pr9965.cpp`
Tests defaulted constructor synthesis for `X<T> : A` where the base ctor is nontrivial and the type is non-literal because of a user destructor. Integration role is special-member generation plus global init of `X<int> x`.

## `sources/llvm-project/clang/test/CodeGenCXX/pragma-followup_inner.cpp`
Loop-hint metadata composition test for nested loops with `unroll_and_jam`, `pipeline_initiation_interval`, `unroll_count`, `vectorize`, and `distribute`. The important study point is how followup metadata threads inner-loop transformations without losing `parallel_accesses`.

## `sources/llvm-project/clang/test/CodeGenCXX/pragma-followup_outer.cpp`
Similar to the previous file, but the stacked pragmas apply to the outer loop. It verifies the exact followup chain from distribute to vectorize to unroll-and-jam to unroll/pipeline metadata; risk is metadata order or omission after pragma stacking.

## `sources/llvm-project/clang/test/CodeGenCXX/pragma-gcc-unroll.cpp`
Front-end coverage for `#pragma GCC unroll` / `nounroll` across `while`, `do`, `for`, range-for, templates, macros, and value-dependent expressions, including `0` special-casing and `-fno-unroll-loops` immunity. Integration role is GCC-compat pragma parsing into LLVM loop metadata.

## `sources/llvm-project/clang/test/CodeGenCXX/pragma-init_seg.cpp`
MSVC `#pragma init_seg` lowering test for `compiler`, `lib`, `user`, and custom section `.asdf`, including anonymous globals, `selectany`, and template statics. Key integration points are `@llvm.global_ctors`, COMDAT selection, sectioned init-function pointers, and `@llvm.used` preservation.

## `sources/llvm-project/clang/test/CodeGenCXX/pragma-loop-distribute.cpp`
Single-feature test that `#pragma clang loop distribute(enable)` adds only `llvm.loop.distribute.enable` to the targeted loop and does not leak to the next one. Risk is pragma scope bleed or wrong metadata attachment.

## `sources/llvm-project/clang/test/CodeGenCXX/pragma-loop-licm.cpp`
Checks `#pragma clang loop licm(disable)` lowers to `!{!"llvm.licm.disable"}` on exactly one loop. It is a narrow front-end metadata emission regression.

## `sources/llvm-project/clang/test/CodeGenCXX/pragma-loop-pr27643.cpp`
Validates interaction between `vectorize(enable)` and `vectorize_width(1/2)`, especially that width `1` alone does not imply enable while width `2` does. Risk is duplicated or incorrectly implied vectorization metadata.

## `sources/llvm-project/clang/test/CodeGenCXX/pragma-loop-predicate.cpp`
Covers `vectorize_predicate(enable/disable)` combined with vectorization enable/disable and width `1` vs `4`. It is mainly about front-end policy: which combinations imply `vectorize(enable)`, which collapse to width-1 nonvectorized loops, and when predicate metadata should be ignored.

## `sources/llvm-project/clang/test/CodeGenCXX/pragma-loop-safety-imperfectly_nested.cpp`
Ensures `assume_safety` access groups propagate to outer-loop accesses even when the inner vectorized loop is imperfectly nested. Study this if changing alias/access-group propagation through nested loop bodies.

## `sources/llvm-project/clang/test/CodeGenCXX/pragma-loop-safety-nested.cpp`
Perfectly nested version of the prior test: inner stores must carry both outer and inner access groups, while loop metadata uses the appropriate `parallel_accesses` set. Risk is under- or over-scoping alias metadata.

## `sources/llvm-project/clang/test/CodeGenCXX/pragma-loop-safety-outer.cpp`
Checks that an outer `assume_safety` vectorized loop records the inner loop’s memory accesses in its `parallel_accesses` metadata even when the inner loop is merely unrolled. This guards outer-loop alias reasoning.

## `sources/llvm-project/clang/test/CodeGenCXX/pragma-loop-safety.cpp`
Baseline access-group test for `vectorize(assume_safety)` and `interleave(assume_safety)`. It verifies loads/stores carry `!llvm.access.group` and loop metadata reflects unroll disable plus width/interleave policy; this is a core front-end aliasing hint regression.

## `sources/llvm-project/clang/test/CodeGenCXX/pragma-loop.cpp`
Broad golden test for `#pragma clang loop` parsing and lowering: vectorize/interleave/unroll/distribute, templates, constant expressions, fixed vs scalable widths, and followup vector metadata. It is the main general loop-hint integration test; any metadata schema or implication change will likely need updates here.

## `sources/llvm-project/clang/test/CodeGenCXX/pragma-pack-2.cpp`
Tests `#pragma pack(push, 2)` on a derived class so `BAR : FOO` gets the expected packed LLVM type. The ABI risk is inheritance layout changes under pack-stack manipulation.

## `sources/llvm-project/clang/test/CodeGenCXX/pragma-pack-3.cpp`
Packed-layout regression with virtual inheritance: `Derived_2 : Derived_1` under `#pragma pack(1)` must preserve the split base layout shown in `%struct.Derived_1.base`. Study this around record layout and virtual base storage.

## `sources/llvm-project/clang/test/CodeGenCXX/pragma-pack.cpp`
Checks a packed virtual-inheritance class `Sub : virtual Base` has the expected LLVM layout and `sizeof(Sub) == 13`. This is an ABI-facing record-layout test on i686 Darwin.

## `sources/llvm-project/clang/test/CodeGenCXX/pragma-pipeline.cpp`
Hexagon-oriented loop test for `pipeline(disable)` and `pipeline_initiation_interval(10)`, including a nested case. It guards front-end emission of `llvm.loop.pipeline.*` metadata and ensures unannotated loops do not get it.

## `sources/llvm-project/clang/test/CodeGenCXX/pragma-strict_gs_check.cpp`
MSVC pragma lowering test: `#pragma strict_gs_check(on)` should force `sspstrong` on the next function when stack protection is enabled. This is a small function-attribute mapping regression.

## `sources/llvm-project/clang/test/CodeGenCXX/pragma-unroll-and-jam.cpp`
Covers `#pragma unroll_and_jam`, counted form, `nounroll_and_jam`, and coexistence with ordinary unroll pragmas. The key risk is emitting the correct distinct metadata for outer vs inner loops and for combined unroll directives.

## `sources/llvm-project/clang/test/CodeGenCXX/pragma-unroll.cpp`
Core unroll-pragmas test for Clang spellings across loop forms, templates, macros, value-dependent expressions, and `0`/`1` semantics, plus a guard that unrelated integer loop hints like `vectorize_width(1)` keep normal behavior. This is the non-GCC companion to `pragma-gcc-unroll.cpp`.

## `sources/llvm-project/clang/test/CodeGenCXX/pragma-visibility.cpp`
Exercises the `#pragma GCC visibility` stack across classes, explicit visibility attrs, template statics/functions, namespaces, and nested push/pop scopes. Integration role is symbol linkage visibility; risk is wrong inheritance of hidden/default visibility into templates or redeclarations.

## `sources/llvm-project/clang/test/CodeGenCXX/pragma-weak.cpp`
`#pragma weak` behavior for C++ entities: source-level names generally do not map to weak C++ mangled symbols, except the exact `extern "C"` case `baz`. Study this if changing pragma name resolution against ABI mangling.

## `sources/llvm-project/clang/test/CodeGenCXX/predefined-expr-cxx14.cpp`
C++14 and PCH coverage for `__func__`, `__FUNCTION__`, and `__PRETTY_FUNCTION__` in ordinary methods, templates, blocks, variadics, `decltype(auto)`, and `constexpr`. Dependencies include Blocks and PCH; risk is pretty-function spelling drift or serialization mismatch.

## `sources/llvm-project/clang/test/CodeGenCXX/predefined-expr-sizeof.cpp`
Simple template-instantiation test that `sizeof(__PRETTY_FUNCTION__)` changes with substituted signatures. It guards compile-time constant formation of predefined-expression strings.

## `sources/llvm-project/clang/test/CodeGenCXX/predefined-expr.cpp`
Exhaustive golden test for predefined function-name expressions across namespaces, templates, anonymous/local/unnamed classes, constructors/destructors, cv/ref qualifiers, lambdas, captured statements, and blocks. It is the main reference file for Clang’s pretty-function formatting behavior; any naming-format change will hit many checks here.

## `sources/llvm-project/clang/test/CodeGenCXX/profile-remap-error.cpp`
Negative profile-remapping test expecting specific diagnostics for a malformed remap file and subsequent remapper/profile failures. External dependencies are the unseen `Inputs/profile-remap-error.map` and `.samples`; risk is degraded diagnostics or wrong error sequencing.

## `sources/llvm-project/clang/test/CodeGenCXX/profile-remap.cpp`
Positive profile-remapping test for sample and instrumented profiles on `Foo::function(X)`. It checks remapped `function_entry_count` and branch weights metadata; risk is incorrect name remapping or inconsistent sample-vs-instrumented weighting behavior.

## `sources/llvm-project/clang/test/CodeGenCXX/ps-dllstorage-vtable-rtti.cpp`
Platform-sensitive test for propagating `dllexport`/`dllimport` from classes or non-inline members to Itanium vtable and RTTI symbols on Windows/PS targets. Key cases are `FullImport/Export`, `PartImport/Export`, and `ConsExport`; this is important for cross-TU ABI linkage correctness.

## `sources/llvm-project/clang/test/CodeGenCXX/ptr-to-datamember.cpp`
Runtime-style codegen test for data-member pointers through multiple and virtual inheritance, including offsets to nested bases and aggregate member access via `F A::*`. It exercises member-pointer constants, lvalue formation, and updates through `.*` / `->*`; risk is ABI offset encoding drift.

## `sources/llvm-project/clang/test/CodeGenCXX/ptr-to-member-function.cpp`
Tests overload-resolution ranking and call lowering for member-function pointers on LP64 vs LP32 Darwin. Important pieces are `X::operator pmfa/pmfb`, `g(pmfc)`, and `B1::pmf`; risk is standard conversion ranking or target-dependent member-pointer representation errors.

## `sources/llvm-project/clang/test/CodeGenCXX/ptrauth-apple-kext-indirect-call-2.cpp`
Apple-kext ptrauth test for qualified virtual calls through vtable symbols rather than direct calls, with multiple inheritance and base-qualified dispatch. It checks signed vtable entries and authenticated indirect calls; risk is wrong slot/discriminator selection in kext mode.

## `sources/llvm-project/clang/test/CodeGenCXX/ptrauth-apple-kext-indirect-call.cpp`
Smaller kext-specific regression showing that qualified calls like `t->Templ::f()` must reference the base template vtable, forcing `Templ<int>` virtuals to instantiate in this TU. Integration role is template emission plus authenticated indirect-call lowering.

## `sources/llvm-project/clang/test/CodeGenCXX/ptrauth-apple-kext-indirect-virtual-dtor-call.cpp`
Qualified virtual destructor counterpart to the prior kext tests. It validates signed vtable destructor entries, deleting-destructor dispatch, and template base destructor instantiation requirements; risk is destructor slot selection or missing template symbols.

## `sources/llvm-project/clang/test/CodeGenCXX/ptrauth-dynamic-cast-exact.cpp`
Optimized exact-`dynamic_cast` coverage with signed vptrs: direct cast, adjusted cast, multi-base cast, and provably invalid cast. Key classes are `C`, `D`, `L`, and `M`; this is where ptrauth interacts with RTTI fast paths and subobject adjustments.

## `sources/llvm-project/clang/test/CodeGenCXX/ptrauth-explicit-vtable-pointer-control.cpp`
Major C++20 feature test for `ptrauth_cxx_vtable_pointer(...)` attributes overriding default/type/address/custom discrimination, including consteval initialization and inheritance cases. It checks both constant initializers and call-site authentication formulas; risk is merging explicit annotations with global ptrauth flags.

## `sources/llvm-project/clang/test/CodeGenCXX/ptrauth-global-constant-initializers.cpp`
Golden IR for signed vtable and VTT pointers in global initializers and constructors across single, multiple, and virtual inheritance on Darwin and ELF. Important globals are `g_b*`, `g_d*`, `g_vb*`, `g_d4`, `g_d5`; risk is constant-folded ptrauth encoding or constructor-store breakage.

## `sources/llvm-project/clang/test/CodeGenCXX/ptrauth-member-function-pointer.cpp`
Comprehensive member-function-pointer + ptrauth ABI test: global constants, vfpthunks, calls, conversions with `resign`, arrays/init-lists, `noexcept`, sret/covariant/trivial_abi cases, and stack-protector exclusions on thunks. This is a central reference file for signed member-function pointer representation and dispatch behavior.

## `sources/llvm-project/clang/test/CodeGenCXX/ptrauth-qualifier-struct.cpp`
Tests `__ptrauth`-qualified data members in structs: address-discriminated members (`SA`) require resigning during copy/move special members, while nondiscriminated members (`SI`) can use `memcpy`. It also shows `trivial_abi` does not make such aggregates pass-by-value when ptrauth semantics require indirect passing.

## `sources/llvm-project/clang/test/CodeGenCXX/ptrauth-rtti-layout.cpp`
RTTI layout test under ptrauth on Darwin vs ELF for `typeid(A)`. The vtable pointer inside `_ZTI1A` is signed in both cases, but Darwin also pointer-tags the name field differently; risk is ABI divergence in emitted `type_info` objects.

## `sources/llvm-project/clang/test/CodeGenCXX/ptrauth-static-destructors.cpp`
Checks signed destructor callbacks in static-destruction registration, both `__cxa_atexit` and `atexit` wrapper paths, with and without function-pointer type discrimination. Integration role is EH/runtime ABI interop for authenticated function pointers.

## `sources/llvm-project/clang/test/CodeGenCXX/ptrauth-throw.cpp`
Exception-throw regression ensuring `__cxa_throw` receives a signed destructor pointer and that a user-defined `__cxa_throw` can call it with the matching `ptrauth` operand. This is a tight EH ABI correctness test.

## `sources/llvm-project/clang/test/CodeGenCXX/ptrauth-thunks.cpp`
Small regression for virtual thunks under ptrauth: the thunked deleting destructor for `Test1::D` must authenticate the signed vtable before use. Study here if changing thunk prologues or virtual-base adjustment code.

## `sources/llvm-project/clang/test/CodeGenCXX/ptrauth-type-info-vtable.cpp`
Tests optional ptrauth discrimination for `std::type_info` vtable pointers, mirroring libc++’s annotation logic. It checks both RTTI object layout and virtual dispatch on `std::type_info*`; risk is feature-flag plumbing between language, library ABI, and CodeGen.

## `sources/llvm-project/clang/test/CodeGenCXX/ptrauth-virtual-function.cpp`
Large end-to-end ptrauth virtual-dispatch file covering signed vtable entries, authenticated calls, covariant returns, multiple/virtual inheritance, constructor/destructor vptr stores, and VTT-based construction on Darwin and ELF. It is the broadest virtual-function ptrauth integration test here; any change to slot discriminators, vptr signing/authentication, or construction-vtable handling will surface in this file.
