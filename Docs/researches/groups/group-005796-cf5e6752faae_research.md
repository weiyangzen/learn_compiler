## `sources/llvm-project/clang/test/CodeGenCXX/type_visibility.cpp`
Purpose: verify how `visibility` and `type_visibility` map to emitted IR for member functions versus RTTI/vtable globals on Darwin, both default and `-fvisibility=hidden`. Key cases are `temp0`-`temp4` and `type0`-`type3`; `FUNS*` check function linkage while `VARS*` check `_ZTV*`, `_ZTI*`, `_ZTS*`. Integration role is CodeGen policy coverage for template instantiations and polymorphic classes; main risk is precedence confusion between entity visibility, type visibility, and TU defaults.

## `sources/llvm-project/clang/test/CodeGenCXX/typeid-cxx11-with-address-space.cpp`
Purpose: ensure `constexpr` `typeid` references in C++11 constants are emitted correctly on GPU-like targets with nontrivial address spaces. `Item`, `make_impl`, `item`, `items`, `x`, and `y` test that typeinfo pointers get `addrspacecast` from RTTI globals in addrspace(1), and addrspace(4) when the default address space is nonzero. Dependency is `<typeinfo>`; risk is constant-evaluation or ABI breakage when address-space-qualified pointers flow through constexpr aggregates.

## `sources/llvm-project/clang/test/CodeGenCXX/typeid-cxx11.cpp`
This is the non-address-space baseline for the previous test: `items`, `x`, and `y` must constant-fold to direct RTTI pointers in ordinary pointer space. It exercises `typeid(T)` inside `constexpr` aggregate construction and `typeid(B{})` on a prvalue. Study note: use it as the simplest reference before reading the address-space variant.

## `sources/llvm-project/clang/test/CodeGenCXX/typeid-most-derived.cpp`
Purpose: check when Clang can avoid vtable-based dynamic `typeid` lookup because the operand is statically known to be most-derived. `base_by_value`, `final_ref`, and `final_deref` must not materialize `%vtable`; `base_ref`, `base_deref`, `nonfinal_ref`, and `nonfinal_deref` must. Integration role is optimization/correctness around RTTI lowering; risk is over-devirtualizing non-final/reference cases.

## `sources/llvm-project/clang/test/CodeGenCXX/typeid-should-throw.cpp`
This file validates null-check insertion for `typeid` of glvalues that can trigger `bad_typeid`. Functions `f1`-`f15` cover comma, conditional, GNU `?:`, casts, array indexing, volatile pointers, and cases that should not check (`f13`-`f15`). It is a good map of expression forms that preserve or lose the “potentially null polymorphic glvalue” property.

## `sources/llvm-project/clang/test/CodeGenCXX/typeid-with-address-space.cpp`
Purpose: verify `typeid` codegen plus exception paths on AMDGPU/SPIR-V targets with address-space-qualified RTTI and personalities. Globals `int_ti`, `A_ti`, `c_ti`, `d_ti`, `a_ti`, `A10_c_ti`, and function `f()` test constant RTTI references, dynamic `typeid(a)`, and null dereference throwing via `__cxa_bad_typeid`. Risk area is mixing C++ EH ABI state with nonzero default pointer address spaces.

## `sources/llvm-project/clang/test/CodeGenCXX/typeid.cpp`
This is the plain-target baseline for `typeid-with-address-space.cpp`. It checks constant RTTI globals, dynamic `typeid(a)` lowering to a runtime global, and null-deref handling in `f()` with `__gxx_personality_v0` and `__cxa_bad_typeid`. Use it to isolate semantic RTTI behavior from address-space complications.

## `sources/llvm-project/clang/test/CodeGenCXX/typeinfo-with-address-space.cpp`
Purpose: test `std::type_info` API calls (`==`, `!=`, `name`, `before`, `hash_code`) when RTTI objects live in target-specific address spaces. It checks both emitted typeinfo objects (`_ZTI*`, `_ZTS*`, `_ZTV*`) and calls in `Fn(B&)`, including addrspacecasts on AMDGPU/SPIR-V versus normal pointers on x86_64. Integration role is ABI-sensitive RTTI interop; risk is mismatched pointer address spaces at call sites.

## `sources/llvm-project/clang/test/CodeGenCXX/ubsan-bitfield-conversion.cpp`
This UBSan test checks `-fsanitize=implicit-bitfield-conversion` instrumentation for narrowing stores into signed and small-width bitfields. `foo1`-`foo4` cover direct assignment, increment, and compound assignment on both `S` and derived `C`, looking for truncate/reconstruct patterns plus `__ubsan_handle_implicit_conversion`. Risk: bitfield lowering can hide the post-truncation value unless CodeGen reconstructs it explicitly.

## `sources/llvm-project/clang/test/CodeGenCXX/ubsan-bitfields.cpp`
Purpose: verify UBSan load checks for invalid enum values stored in bitfields, while avoiding false positives for C++ `bool` bitfields. `load(S*)` must mask to 10 bits and call `__ubsan_handle_load_invalid_value` if outside enum range; `load_cpp_bool(Bool*)` must not. Integration role is sanitizer selectivity around packed fields.

## `sources/llvm-project/clang/test/CodeGenCXX/ubsan-coroutines.cpp`
This is a crash-regression test: compiling a coroutine under `-fsanitize=null` and running LLVM coroutine passes must succeed. It supplies minimal `std::coroutine_traits`, `coroutine_handle`, `suspend_always`, `task`, and `awaitable` scaffolding plus `main()`. There are no fine-grained IR assertions; the risk under test is pass-pipeline instability, not semantics.

## `sources/llvm-project/clang/test/CodeGenCXX/ubsan-ctor-srcloc.cpp`
Purpose: ensure alignment UBSan constructor instrumentation records real source locations and does not emit zero-initialized metadata blobs. `B` uses inherited constructors, an explicit delegating base-init `B::B() : A(1)`, and a block capture in `foo()`, with `SRCLOC` checks anchoring line/column pairs. Study note: this is about diagnostic metadata provenance, not runtime behavior.

## `sources/llvm-project/clang/test/CodeGenCXX/ubsan-devirtualized-calls.cpp`
This file checks that UBSan vptr/null instrumentation survives devirtualization and static casts. `t1`-`t5` cover devirtualized final calls, multiple inheritance, bad downcasts, and a mix of `__ubsan_handle_dynamic_type_cache*` plus `__ubsan_handle_type_mismatch`. Main risk is optimizer-assisted call simplification accidentally dropping dynamic-type checks.

## `sources/llvm-project/clang/test/CodeGenCXX/ubsan-function-noexcept.cpp`
Purpose: verify function sanitizer type hashing ignores `noexcept` in function identity metadata. `f` and `f_noexcept` must share the same `!func_sanitize` node; `g(void (*)() noexcept)` checks the runtime hash comparisons before indirect call. Integration role is ABI-stable function type checking; risk is treating exception specifications as distinct sanitizer types.

## `sources/llvm-project/clang/test/CodeGenCXX/ubsan-global-alignment.cpp`
This test checks alignment sanitizer behavior on external globals. `load_extern_global()` documents a known constant-folding gap where no diagnostic is emitted for `g_S.I`, while `load_from_extern_array()` must emit a real runtime alignment check for `array_S[I].I`. Study note: the file is partly a regression harness for PR32630.

## `sources/llvm-project/clang/test/CodeGenCXX/ubsan-new-checks.cpp`
Purpose: validate alignment sanitizer checks around `new`, `new[]`, placement new, constructor default arguments, inherited construction, and vector types. `func_01`-`func_15` ensure checks appear exactly once per allocation/use site and include both object-alignment and nested allocation checks where needed (`S3`). Risk area is duplicated or omitted checks when constructors or placement forms obscure the allocation boundary.

## `sources/llvm-project/clang/test/CodeGenCXX/ubsan-nullability-arg.cpp`
This file covers `_Nonnull` argument checks for C++ member pointers across Itanium and MSVC ABIs. `method_ptr::test1` checks method-pointer nullability, while `data_ptr::test1` checks data-member pointers using the ABI-specific null sentinel (`-1` for data member pointers). Integration role is ABI-aware sanitizer lowering for non-plain-pointer types.

## `sources/llvm-project/clang/test/CodeGenCXX/ubsan-nullability-assign.cpp`
Purpose: verify nullability-assignment checks when storing into `_Nonnull` fields inside structs and unions. `f1(int *p)` writes through `u.s1.p` and `u.s2.s1.p`, expecting null checks and `__ubsan_handle_type_mismatch` before the store. Risk is union/member-path lowering bypassing field-level nullability instrumentation.

## `sources/llvm-project/clang/test/CodeGenCXX/ubsan-suppress-checks.cpp`
This test ensures UBSan does not redundantly instrument obviously non-null/non-misaligned operations, while still checking real `this`/cast/member accesses. It covers locals, arrays, lambdas, references, conversion operators, dynamic/reinterpret casts, and virtual calls through `A`, `B`, `Base`, `Derived`. Study note: it is mostly about suppression heuristics and “one check per access path” discipline.

## `sources/llvm-project/clang/test/CodeGenCXX/ubsan-type-checks.cpp`
Purpose: baseline type-check sanitizer coverage for `alignment`, `null`, `object-size`, and `vptr`. `A::do_nothing` vs `B::do_nothing` separate empty/non-empty object checks; `invalid_cast` and `invalid_cast2` verify how null checking combines with vptr cache-miss instrumentation. Integration role is core sanitizer plumbing for member access and bad polymorphic casts.

## `sources/llvm-project/clang/test/CodeGenCXX/ubsan-unreachable.cpp`
This file checks that `-fsanitize=unreachable` strips `noreturn` assumptions from functions and call sites, then injects `__ubsan_handle_builtin_unreachable` after calls that should not return. It covers plain functions, static members, regular members, and member-function-pointer calls. Risk: keeping `noreturn` would let optimizers erase the sanitizer trap path.

## `sources/llvm-project/clang/test/CodeGenCXX/ubsan-vtable-checks.cpp`
Purpose: ensure null/vptr sanitizers run before vtable loads, including MS ABI and pointer-authenticated targets. `get_v`, `delete_it`, and `dyncast` check ordering of type checks versus virtual call/delete/dynamic_cast, and ptrauth-specific stripping/authentication before hashing or calls. This is ABI-heavy; the main risk is touching the vtable before validating the object pointer/dynamic type.

## `sources/llvm-project/clang/test/CodeGenCXX/unaligned-member-qualifier.cpp`
This is a mangling/codegen test for `__unaligned` member function qualifiers under MS extensions. Four overload definitions on `A::foo` (``, `const`, `volatile`, `const volatile`) must produce mangled names containing the unaligned qualifier and appropriate calling convention. Integration role is ABI surface correctness.

## `sources/llvm-project/clang/test/CodeGenCXX/unaligned.cpp`
Purpose: confirm `alignof(__unaligned int)` lowers to `1` under MS extensions. The whole test is `foo()` returning that constant, so it acts as a minimal semantic baseline for `__unaligned`. Risk is front-end type system drift rather than IR complexity.

## `sources/llvm-project/clang/test/CodeGenCXX/uncode-string.cpp`
This test validates wide-string Unicode escape lowering: `wchar_t s[] = L"\u2722";` must become `[2 x i32] [10018, 0]` on the target. It is a tiny encoding/codegen regression test with no external dependencies.

## `sources/llvm-project/clang/test/CodeGenCXX/uncopyable-args.cpp`
Purpose: exhaustively test ABI rules for by-value passing of aggregates whose copy/move constructors are trivial, deleted, defaulted, or implicitly deleted, across Itanium old/new ABI modes, PS4/PS5, and Win64 MSVC versions. Namespaces like `trivial`, `move_ctor`, `all_deleted`, `two_copy_ctors`, and `implicitly_deleted_copy_ctor` verify whether calls pass scalars directly or indirect `ptr noundef dead_on_return`. This is a dense ABI policy matrix; the main study note is that constructor availability and triviality affect call ABI independently of source-level brace initialization legality.

## `sources/llvm-project/clang/test/CodeGenCXX/union-dtor.cpp`
This regression test ensures user-defined union/anonymous-union destructors do not emit calls to inactive variant-member ctors/dtors. `FooBar` and `Variant` contain impossible-to-instantiate `Foo<>` and real `Bar`, and the FileCheck asserts those member ctor/dtor names never appear. Risk is variant-member lifetime code accidentally synthesized for unions.

## `sources/llvm-project/clang/test/CodeGenCXX/union-tbaa2.cpp`
Purpose: verify TBAA metadata for stores through union members uses omnipotent-char-based aliasing rather than overly precise struct member tags. `A` writes AVX `__m256d` members `a` and `b` of a union that aliases `double c[8]`, and checks `tbaa !{!"omnipotent char", ...}`. Integration role is optimizer soundness for union aliasing.

## `sources/llvm-project/clang/test/CodeGenCXX/unknown-anytype.cpp`
This file exercises the Clang-specific `__unknown_anytype` extension for variables and functions, including varargs, casts, member functions, `extern "C"`, sret returns, and function-pointer reinterpretation. `test0`-`test11` confirm CodeGen picks a concrete call/load ABI from the contextual cast without crashing. Risk is ABI ambiguity: the extension relies on contextual type recovery at each use site.

## `sources/llvm-project/clang/test/CodeGenCXX/unwind-inline-asm.cpp`
Purpose: check inline asm with and without `"unwind"` produces `invoke` versus `call`, so stack unwinding honors C++ destructors. `test()` creates a `DropBomb`, executes `asm volatile("call trap")`, then conditionally defuses it. Integration role is EH correctness around inline asm side effects.

## `sources/llvm-project/clang/test/CodeGenCXX/used-decl-visitor.cpp`
This is a no-assert regression test for `UsedDeclVisitor`. A static `A a;` feeds a default argument in `B(int b = a.a)`, and `foo()` default-constructs `B`. No IR checks exist; the sole purpose is proving CodeGen/AST visitation tolerates this dependency chain.

## `sources/llvm-project/clang/test/CodeGenCXX/value-init.cpp`
Purpose: broad coverage for value-initialization zeroing and constructor emission across aggregates, arrays, pointer-to-member fields, inheritance, templates, virtual bases, and C++98 vs C++17 differences. Key namespaces include `ptrmem`, `PR9801`, `zeroinit`, `test6`, `PR11124`, `PR20256`, and `transparent_init_list`; checks focus on `memset`, `memcpy`, constructor loops, and when zero-init is suppressed. This is a central study file for how Clang stages zero-initialization before user constructors.

## `sources/llvm-project/clang/test/CodeGenCXX/vararg-conversion-ctor.cpp`
This test ensures a variadic conversion constructor remains called through a variadic IR signature. Global objects `a`, `b`, and array elements of `c` in `main()` all funnel through `A::A(...)`, and checks look for `call void (ptr, ...)`. Risk is accidentally lowering constructor calls as fixed-arity.

## `sources/llvm-project/clang/test/CodeGenCXX/vararg-non-pod-ms-compat.cpp`
Purpose: document MS compatibility behavior for passing non-POD C++ objects to ellipsis functions on Win32/Win64. `test(X x)` shows x86 using `inalloca` aggregate passing and x64 flattening to the underlying `int` payload load, with no `llvm.trap`. Integration role is compatibility, not standard conformance.

## `sources/llvm-project/clang/test/CodeGenCXX/vararg-non-pod.cpp`
This is the Itanium counterpart: passing non-POD `X` through `...` is rejected at IR level by emitting `llvm.trap()` before `vararg(x)`. It is a compact policy contrast with the MS-compat test.

## `sources/llvm-project/clang/test/CodeGenCXX/varargs.cpp`
Purpose: verify ordinary C++ varargs lowering. `test0::test1(...)` must stay variadic in IR even if `va_start` is impossible, and `test1::foo(...)` shows small aggregate `A` copied/loaded into the vararg call slot. Study note: the optimizer warning avoidance mentioned in the comment explains why true varargs IR matters.

## `sources/llvm-project/clang/test/CodeGenCXX/variadic-templates.cpp`
This file checks simple pack expansion semantics in IR: `get_num_types` returns `sizeof...(Types)`, and `test1::foo<>` handles an empty pack in an initializer list by still allocating a one-element array. Integration role is template-instantiation correctness for empty packs.

## `sources/llvm-project/clang/test/CodeGenCXX/vcall-visibility-metadata.cpp`
Purpose: validate `!vcall_visibility` metadata on vtables under whole-program-vtables/LTO, including anonymous namespaces, hidden/default visibility, inheritance, and `[[clang::lto_visibility_public]]`. Classes `A`-`G` drive TU-local (`2`), DSO-local (`1`), or absent metadata, plus ThinLTO summary entries. Risk is incorrect visibility classification reducing optimization opportunities or breaking whole-program-vtable assumptions.

## `sources/llvm-project/clang/test/CodeGenCXX/vector-size-conditional.cpp`
This is a type-conversion stress test for the conditional operator when the condition is a vector type. `TwoVectorOps`, `TwoScalarOps`, and `OneScalarOp` verify vector elementwise truth tests (`icmp ne` against zero), scalar splatting, and scalar/vector usual arithmetic conversions across ints, floats, doubles, and long long vectors. Study note: it is a good reference for how Clang represents vectorized ternaries as `select <N x i1>`.

## `sources/llvm-project/clang/test/CodeGenCXX/vector-splat-conversion.cpp`
Purpose: check scalar-to-vector splats and boolean/vector conversion semantics for ext-vector and GCC vector types. `MandelbrotPolyCalcSIMD8`, `BoolConversion`, and `FloatToIntConversion` verify compile-time vector constants, `true` mapping to all-ones / `-1.0`, and scalar `fptosi` followed by insertelement+shufflevector splats. Integration role is vector ABI/IR formation correctness.

## `sources/llvm-project/clang/test/CodeGenCXX/virt-canonical-decl.cpp`
This is a smoke test that virtual destructors on `Base` and derived `Foo` can be defined from canonical declarations without CodeGen issues. No FileCheck assertions are present; it mainly guards declaration/definition canonicalization.

## `sources/llvm-project/clang/test/CodeGenCXX/virt-dtor-gen.cpp`
Purpose: ensure a virtual destructor definition for `Foo` emits the deleting destructor form (`D0`) in addition to other required Itanium variants. The test is minimal but ABI-critical.

## `sources/llvm-project/clang/test/CodeGenCXX/virt-dtor-key.cpp`
This file checks whether RTTI for a class with an out-of-line virtual destructor is emitted as strong `constant` or `linkonce_odr`, depending on GNU/Linux versus MinGW/Cygwin triples. `foo::~foo()` is the key function driving emission policy. Risk is platform-specific key-function handling drift.

## `sources/llvm-project/clang/test/CodeGenCXX/virt-template-vtable.cpp`
Purpose: verify vtable linkage for template classes with implicit/explicit instantiation and inheritance. `A<T>`, `B : A<int>`, `extern template class A<short>`, and `C/D` check `linkonce_odr` versus `weak_odr` vtables and that virtual methods are emitted where required. Integration role is template vtable ownership.

## `sources/llvm-project/clang/test/CodeGenCXX/virt-thunk-reference.cpp`
This is a no-crash test for virtual thunks involving reference parameters in multiple inheritance. `C : A, B` overrides `aa(int&)` and `bb(int&)`; the file makes sure thunk generation succeeds.

## `sources/llvm-project/clang/test/CodeGenCXX/virtual-base-cast.cpp`
Purpose: validate codegen for converting a most-derived pointer through virtual bases under Itanium and MSVC ABIs. Functions `a`, `b`, `c`, and `d` inspect vbase offsets via negative-offset loads (Itanium) or vbtable lookups (MSVC), including a nonzero `vbptr` offset inside `F`. This is pure ABI layout logic; wrong offsets would silently misaddress base subobjects.

## `sources/llvm-project/clang/test/CodeGenCXX/virtual-base-ctor.cpp`
This optimization regression ensures the constructor of `B x;` with virtual base `A` constant-folds enough that globalopt can compute `y = 2`. `A::A()` stores `((this - &x)/sizeof(void*))`, and the optimized IR should reduce that to a constant global initializer. Study note: it couples virtual-base layout with whole-program constant evaluation.

## `sources/llvm-project/clang/test/CodeGenCXX/virtual-base-destructor-call.cpp`
Purpose: check complete/base/deleting destructor sequencing for templates with virtual bases (`basic_ios`, `basic_istream`, `basic_iostream`). The FileCheck patterns distinguish `D1`, `D2`, and `D0`, ensuring complete dtors call virtual-base dtors and deleting dtors call `operator delete`. Integration role is Itanium destructor ABI correctness with virtual inheritance.

## `sources/llvm-project/clang/test/CodeGenCXX/virtual-bases.cpp`
This file covers constructor aliasing (`C1` -> `C2`), VTT-taking base constructors for virtual inheritance, duplicate virtual-base construction avoidance (`PR6251`), and alignment differences when constructing virtual versus nonvirtual base subobjects. `virtualBaseAlignment::B`/`C` show that the same field store can have different alignment in base and complete ctors. Risk is double construction or misaligned stores in virtual-inheritance layouts.

## `sources/llvm-project/clang/test/CodeGenCXX/virtual-compare.cpp`
Purpose: verify defaulted comparison operators can become virtual entries in complex class hierarchies. `X`, `Y`, and `A : X, Y` exercise vtable composition for defaulted `<=>`, implicit copy assignment, implicit destructor, and equality operator, plus secondary-base thunks. Integration role is newer C++ operator synthesis interacting with classic virtual dispatch ABI.

## `sources/llvm-project/clang/test/CodeGenCXX/virtual-destructor-calls.cpp`
This test checks destructor aliasing and call chains for classes `A`, `B`, and `C`, including member destruction and qualified base-destructor calls in a template (`PR12798`). `B`’s complete dtor aliases its base dtor, deleting dtors call `operator delete`, and `p->A::~A()` must not dispatch virtually. Risk is conflating qualified destructor calls with virtual destruction.

## `sources/llvm-project/clang/test/CodeGenCXX/virtual-destructor-synthesis.cpp`
Purpose: ensure building `pile_box(box*)` triggers synthesized virtual destructor support, notably an `operator delete` reference for base `box`. This is a compact regression for implicit virtual dtor machinery.

## `sources/llvm-project/clang/test/CodeGenCXX/virtual-function-attrs.cpp`
This file checks emitted attributes and calling conventions on virtual members and destructors. `A::f` is defined, `g` and dtor variants are declared, and FileCheck confirms `unnamed_addr` plus target-specific member-function calling convention consistency. Integration role is ABI surface consistency for virtual member declarations.

## `sources/llvm-project/clang/test/CodeGenCXX/virtual-function-calls.cpp`
Purpose: baseline virtual call lowering, including virtual bases and `[[noreturn]]` virtuals under `-fstrict-vtable-pointers`. `PR5021` covers ordinary and virtual-base calls; `VirtualNoreturn::f` checks that a virtual call to a noreturn function is still emitted as a call without immediately marking following IR unreachable, while optimized mode adds invariant-load metadata. Risk is over-propagating noreturn or mishandling vtable invariants.

## `sources/llvm-project/clang/test/CodeGenCXX/virtual-function-elimination.cpp`
This file validates when Clang emits `llvm.type.checked.load` for hidden classes under whole-program-vtables + VFE and when it falls back to normal vtable loads. `A`, `B`, and `C` show the split for default visibility, public LTO visibility, and hidden visibility; `test_5` extends that to member-function-pointer virtual calls. Integration role is devirtualization-enabling metadata/codegen.

## `sources/llvm-project/clang/test/CodeGenCXX/virtual-functions-incomplete-types.cpp`
Purpose: ensure virtual functions involving incomplete return types can still be declared/emitted correctly. `B::g()` returns incomplete `A` and remains only declared, while `D::g()` returns `C` after `C` becomes complete. Risk is premature codegen assumptions about return type completeness.

## `sources/llvm-project/clang/test/CodeGenCXX/virtual-implicit-copy-assignment.cpp`
This test checks that an implicitly generated virtual copy-assignment override for `D : B` is installed in `D`’s vtable and emitted as linkonce_odr. It is small but ABI-relevant because copy assignment participates in virtual dispatch here.

## `sources/llvm-project/clang/test/CodeGenCXX/virtual-implicit-move-assignment.cpp`
The move-assignment analogue of the previous file: abstract base `B` declares pure virtual `operator=(D&&)`, and derived `D` must get an implicit virtual move-assignment definition referenced by its vtable. Study note: it confirms synthesis for special members beyond destructors.

## `sources/llvm-project/clang/test/CodeGenCXX/virtual-inherited-destructor.cpp`
This is a smoke test that inheriting a virtual destructor through `B : A` and creating global `B x;` does not break IR emission. No fine-grained ABI assertions are present.

## `sources/llvm-project/clang/test/CodeGenCXX/virtual-operator-call.cpp`
Purpose: verify virtual operator calls are dispatched correctly. In `f(A a, A *ap)`, unary `-a` is a direct nonvirtual call on the by-value object, while `-*ap` is an indirect virtual call through the vtable. It is a small operator-syntax sanity test.

## `sources/llvm-project/clang/test/CodeGenCXX/virtual-pseudo-destructor-call.cpp`
This file checks that `a->~A()` for a class with a virtual destructor lowers as a virtual call sequence: load vtable, fetch callee, call it. Integration role is correctness for pseudo-destructor syntax on polymorphic types.

## `sources/llvm-project/clang/test/CodeGenCXX/visibility-dllstorageclass.cpp`
Purpose: map Windows DLL storage class semantics to ELF-style visibility under `-fvisibility-from-dllstorageclass`, including explicit override flags. It tests locals, functions, variables, aliases, declarations, weak declarations, type visibility, `#pragma GCC visibility`, and how `dllexport`/`dllimport` override attributes. Risk is precedence bugs between command-line defaults, DLL storage, and source annotations.

## `sources/llvm-project/clang/test/CodeGenCXX/visibility-global-new-delete.cpp`
This is a focused test for `-fvisibility-global-new-delete=*` affecting the implicit declaration/definition visibility of global `operator delete(void*)`. The same definition is checked under hidden/default/protected/source modes; it is ABI surface policy, not behavior.

## `sources/llvm-project/clang/test/CodeGenCXX/visibility-hidden-extern-templates.cpp`
Purpose: ensure extern-template declarations under `-fvisibility=hidden` interact correctly with emitted and non-emitted inline/template members. `X<int>` definitions should be hidden and emitted where instantiated; `X<char>` with only `extern template` leaves `f()` declared and `g()` available_externally. Study note: it distinguishes declaration suppression from visibility propagation.

## `sources/llvm-project/clang/test/CodeGenCXX/visibility-inlines-hidden-static-local-var.cpp`
This file checks the newer `-fvisibility-inlines-hidden-static-local-var` behavior: static locals inside inline functions/methods can be forced hidden independently of non-inline locals. `f1`, `f2`, `S::f3`, `f4`-`f7`, and `S2::f8` separate inline vs non-inline and default-visible vs class-visible cases. Risk is accidentally applying function visibility rules to storage duration entities too broadly.

## `sources/llvm-project/clang/test/CodeGenCXX/visibility-inlines-hidden-staticvar.cpp`
Purpose: compare static-local variable visibility with and without `-fvisibility-inlines-hidden`, and under hidden/protected TU visibility. Functions `func`, `inline_func`, `hidden_func`, `inline_hidden_func`, `default_func`, and `ExportedClass` methods show that static locals generally stay internal or preserve explicit/default class visibility rather than blindly inheriting hidden inline-function visibility. Good study file for “function visibility vs static local symbol visibility” separation.

## `sources/llvm-project/clang/test/CodeGenCXX/visibility-inlines-hidden.cpp`
This is the main test for `-fvisibility-inlines-hidden` across ordinary inline members, templates, explicit instantiations, GNU inline, lambdas, extern templates, and default-visible classes/namespaces. `X0`, `X1`, `X2`, `test1`-`test6`, `PR11642`, `test3`/`test4`, and `PR34811` verify which bodies become `linkonce_odr hidden`, `available_externally`, or remain default-visible. Risk is subtle: explicit visibility attributes and explicit instantiations often override the global inline-hiding rule.

## `sources/llvm-project/clang/test/CodeGenCXX/visibility-ms-compat.cpp`
Purpose: model the driver behavior of `-fvisibility-ms-compat` via `-fvisibility=hidden -ftype-visibility=default`. `test0`-`test5` show member function visibility can remain hidden while RTTI/typeinfo for default-visible types stays default, especially for templates and explicitly hidden/default classes. Integration role is matching MSVC-ish symbol exposure semantics on non-Windows targets.

## `sources/llvm-project/clang/test/CodeGenCXX/visibility-pr36810.cpp`
This regression checks that a default-visible class template specialization using `std::shared_ptr` with `__type_visibility__("default")` still emits its member definition with the expected visibility even when an unrelated global `g` may or may not be defined. The key symbol is `i<>::foo()`. Risk is hidden/default visibility interaction through template default arguments and type-visible library templates.

## `sources/llvm-project/clang/test/CodeGenCXX/visibility.cpp`
Purpose: the large umbrella test for Clang C++ visibility propagation across namespaces, classes, nested classes, templates, non-type template arguments, explicit instantiations/specializations, RTTI/vtables/VTTs, static locals, inline members, anonymous namespaces, and pragma-applied visibility. It covers many edge cases (`Test1`-`test75`, `PR*`, `pragma_test`) and repeatedly contrasts default versus `-fvisibility=hidden`. This is the primary study file for Clang’s visibility lattice; the biggest risk is precedence mistakes between explicit attributes, template argument visibility/linkage, namespace pragmas, and TU defaults.

## `sources/llvm-project/clang/test/CodeGenCXX/vla-consruct.cpp`
Purpose: verify construction, destruction, sizing, and EH cleanup for multidimensional VLA arrays of class type. `test(int n)` allocates `S array_t[n][n+1]`, runs constructor loops, computes `sizeof` values, calls `print`, and emits reverse destruction plus stack restore on normal and exceptional exits. Integration role is one of the most detailed references for C++ VLAs with nontrivial ctors/dtors.

## `sources/llvm-project/clang/test/CodeGenCXX/vla-lambda-capturing.cpp`
This file checks lambda capture lowering when captured entities include VLA bounds and VLA storage addresses, including nested lambdas and PCH replay. `g`, template `f`, and template `b` verify the synthesized closure layouts, captured size fields, saved buffer pointers, and stack save/restore around `__typeof(buffer)`/`sizeof` use. Risk is that VLA capture needs both runtime extent values and backing storage pointers, not just ordinary references.

## `sources/llvm-project/clang/test/CodeGenCXX/vla.cpp`
Purpose: baseline VLA semantics in C++ across x86_64 and AMDGCN, including template-instantiated bounds, references to VLA typedefs, and range-for over VLAs. `f`, `test0`, `test2`, and `test3` check bound capture timing, address-space-sensitive allocas on AMDGCN, indexed access math, and end-pointer calculation for range iteration. Study note: the tests emphasize that `sizeof` and iteration use the original captured bounds even after the bound variables are reassigned.

## `sources/llvm-project/clang/test/CodeGenCXX/vlt_to_reference.cpp`
This is a small codegen sanity test for passing a reference to a pointer-to-pointer (`dyn_array **&`) and indexing a flexible-array-member-like tail `data[]`. `main()` forwards `d` into `foo`; the check only ensures the call/return path is emitted correctly.

## `sources/llvm-project/clang/test/CodeGenCXX/volatile-1.cpp`
Purpose: extensive regression coverage for volatile lvalue/rvalue behavior differences between C++98 and C++11, especially around complex numbers, assignments, casts, comma/conditional operators, and overloaded assignment on volatile structs. The single `test()` function asserts exact volatile load/store patterns, often noting deliberate divergence from GCC. It is a deep study file for front-end rules on when an expression counts as a use requiring an lvalue-to-rvalue conversion.

## `sources/llvm-project/clang/test/CodeGenCXX/volatile.cpp`
This smaller volatile test focuses on avoiding bogus lvalue-to-rvalue conversion on volatile reference results and on the C++98 vs C++11 rule change for plain volatile glvalue expressions. `test0::A::operator=` and `test1::test()`/`PR40642::S<T>::foo()` are the key symbols. Integration role is semantic correctness for volatile references and array indexing through volatile-qualified pointers.

## `sources/llvm-project/clang/test/CodeGenCXX/vtable-align-address-space.cpp`
Purpose: verify vtable, RTTI, and type-name object layout/alignment on AMDGPU where these globals live in addrspace(1). `A` provides a simple polymorphic class; checks ensure the vtable entries and `_ZTI1A` use address-space-qualified pointers with 8-byte alignment. Risk is ABI mismatch between function pointers in generic space and vtable storage space.

## `sources/llvm-project/clang/test/CodeGenCXX/vtable-align.cpp`
This is the plain-target alignment baseline for the previous file. It confirms `_ZTV1A` and `_ZTI1A` are aligned to 4 bytes on i386 and 8 bytes on x86_64, with expected Itanium vtable layout. Useful as the minimal vtable layout reference.

## `sources/llvm-project/clang/test/CodeGenCXX/vtable-assume-load-address-space.cpp`
Purpose: test `llvm.assume` insertion after constructors establish known vtable values on address-space-sensitive targets, under `-fstrict-vtable-pointers`. Namespaces `test1`-`test9` cover single inheritance, multiple inheritance, virtual inheritance, `__declspec(novtable)`, externally owned vtables, inline virtuals, and hidden virtual methods, with all comparisons performed against addrspace(1) vtable addresses. Risk is generating assumes when vtables are unavailable/unstable, or missing them where profitable.

## `sources/llvm-project/clang/test/CodeGenCXX/vtable-assume-load.cpp`
This is the non-address-space counterpart to the previous test: same scenarios (`test1`-`test9`), but with ordinary pointers. It serves as the readable baseline for when Clang may emit post-construction `llvm.assume` on vtable loads and when it must avoid doing so because of `novtable`, external vtables, inline virtuals, or hidden methods.
