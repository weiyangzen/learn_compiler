## `sources/llvm-project/clang/test/CodeGenCXX/aarch64-sve-vector-init.cpp`
- Purpose: AArch64 SVE CodeGen regression test for zero-initialization and copy-initialization of Clang’s builtin scalable vector, predicate, count, and tuple types under `-target-feature +sve` and latest ABI mode. It checks exact LLVM IR shapes for locals, parameter passing, tuple coercion, and `zeroinitializer` stores.
- Key points: `test_locals` covers `__SV*` scalars, `__clang_sv*x{2,3,4}_t` tuples, `__SVBool_t`, `__SVCount_t`, and `__SVMfloat8_t`; `test_copy_*` validates copy construction lowering; `vec_t` exercises typedef handling from reduced issue 107609. Risks/study notes: this is ABI-sensitive rather than algorithmic; tuple arguments are coerced through aggregate IR plus `insertvalue`, and predicate/count types use smaller alignment (`align 2`) than data vectors.

## `sources/llvm-project/clang/test/CodeGenCXX/abstract-class-ctors-dtors.cpp`
- Purpose: Verifies that Clang does not emit the complete constructor for an abstract class, while still emitting the base constructor and both destructor entry points for Itanium ABI lowering.
- Key points: abstract `A` has pure virtual `f`, out-of-line `A::A()` and `A::~A()`, and checks specifically forbid `_ZN1AC1Ev` while requiring `_ZN1AC2Ev`, `_ZN1AD2Ev`, and `_ZN1AD1Ev`. Study note: useful for understanding when abstractness suppresses complete-object ctor emission but not destructor variants.

## `sources/llvm-project/clang/test/CodeGenCXX/address-of-fntemplate.cpp`
- Purpose: Tests template function address resolution and emission when taking addresses of overloaded function templates.
- Key points: `test()` distinguishes `void (*p)(int) = &f;` from `void (*p2)() = f<int>;`, forcing emission of both `_Z1fIiEvT_` and `_Z1fIiEvv`; `PR6973` checks taking `&g<int>` through member call `xf.f(&g<int>)`. Study note: the file is about overload/template selection and mangling, not runtime behavior.

## `sources/llvm-project/clang/test/CodeGenCXX/address-space-cast-coerce.cpp`
- Purpose: AMDGCN ABI/codegen regression for arithmetic on a 1-lane `ext_vector_type` wrapper with unions/inheritance, ensuring result coercion is lowered correctly.
- Key points: `my_vector_base`, `my_vector_type`, and `operator+` construct `char1`; `mane()` expects the add to return/coerce through `i16`, then truncate back to `i8` before storing. Risks/study notes: the interesting behavior is ABI coercion of single-element vector-like types, not address spaces despite the filename.

## `sources/llvm-project/clang/test/CodeGenCXX/address-space-cast.cpp`
- Purpose: Verifies explicit casts from generic pointers to AMDGCN private address space emit `addrspacecast` in assignments and call arguments.
- Key points: `__private__` is `address_space(5)`; `test_cast` covers casts among `char*`, `void*`, `int*`, stores into private pointers, and calls to `func_pchar`, `func_pvoid`, and `func_pint`; `fn(Derived*)` also checks C++ base-pointer conversion in a private AS context. Study note: this is a direct IR-shape test for address-space-qualified pointer conversions.

## `sources/llvm-project/clang/test/CodeGenCXX/address-space-of-this.cpp`
- Purpose: Expected-failure test documenting that address-space-qualified C++ methods/constructors are not yet supported in this SPIR configuration.
- Key points: `MyType(int) __attribute__((address_space(10)))` and global `m` in AS10 would ideally lower via an `addrspacecast` call to the constructor. Risks/study notes: the `XFAIL: *` and FIXME are the main content; this file serves as a feature gap marker rather than a passing regression.

## `sources/llvm-project/clang/test/CodeGenCXX/address-space-ref.cpp`
- Purpose: Checks reference parameter/result attributes for alternate address spaces, especially `dereferenceable` and `nonnull`.
- Key points: complete type alias `a __attribute__((address_space(1)))` in `foo` should get `dereferenceable(4)` on args/result; incomplete AS1 type `b` in `bar` should get neither `dereferenceable` nor `nonnull`; incomplete AS0 type `bc&` in `bar2` is sensitive to `-fno-delete-null-pointer-checks`. Study note: good reference for how completeness and null-pointer assumptions affect emitted IR attributes.

## `sources/llvm-project/clang/test/CodeGenCXX/aix-alignment.cpp`
- Purpose: AIX ABI regression covering array-new cookie layout, delete[] cookie lookup, and `sret`/copy alignment for aggregate returns on 32-bit vs 64-bit AIX.
- Key points: `B *allocBp()` checks `new B[0]` allocation size type-width; `bar()` checks cookie load via target-specific pointer arithmetic; `D foo(D x)` checks `sret(%struct.D) align 4` and `llvm.memcpy` width differences (`i32` vs `i64`). Risks/study notes: the file is mostly ABI layout validation, not semantic behavior.

## `sources/llvm-project/clang/test/CodeGenCXX/aix-constructor-attribute.cpp`
- Purpose: Tests lowering of `__attribute__((constructor(priority)))` on AIX/XCOFF when `-fno-use-cxa-atexit` is active.
- Key points: `foo`, `foo2`, and `foo3` become entries in `@llvm.global_ctors` with priorities `180` and `65535`; the global object `t` also contributes normal C++ init/dtor registration, with `_GLOBAL__sub_I__` and `_GLOBAL__D_a`. Study note: useful for AIX-specific ctor ordering and coexistence with ordinary global-object initialization.

## `sources/llvm-project/clang/test/CodeGenCXX/aix-destructor-attribute.cpp`
- Purpose: AIX/XCOFF regression for `__attribute__((destructor))`, comparing direct `llvm.global_dtors` registration with the `-fregister-global-dtors-with-atexit` mode.
- Key points: without registration, `bar`, `bar2`, `bar3`, and `_GLOBAL__D_a` appear directly in `@llvm.global_dtors`; with registration, Clang synthesizes `__GLOBAL_init_*` wrappers calling `atexit` and `__GLOBAL_cleanup_*` wrappers using `unatexit` plus fallback destructor calls. Risks/study notes: the generated cleanup control flow is the behavior under test; note that even odd signatures like `bar3(int)` are still exercised for registration mechanics.

## `sources/llvm-project/clang/test/CodeGenCXX/aix-static-init-temp-spec-and-inline-var.cpp`
- Purpose: Exercises AIX handling of inline variables, variable templates, template static data members, and explicit specializations with nontrivial construction/destruction.
- Key points: `test1::t0`, variable template `t1<T>`, inline variable `t2`, and `test2::A<T>::instance` generate guard variables, per-object ctor/dtor thunks, `atexit`/`unatexit` finalizers, and `_GLOBAL__sub_I__`/`_GLOBAL__D_a`; `foo()` references `t1<int>` to force instantiation. Risks/study notes: this file is dense with AIX-specific static-init plumbing and is good for studying which entities use `__cxa_guard_*` versus simple one-byte guards.

## `sources/llvm-project/clang/test/CodeGenCXX/aix-static-init.cpp`
- Purpose: Baseline AIX static initialization/destruction test for ordinary globals, dynamic initialization from function calls, `constinit`, and local statics.
- Key points: `test1::t1/t2`, `test2::x = foo()`, `test3::constinit t`, and `test4::staticLocal` drive generation of `__cxx_global_var_init*`, `__dtor__*`, `__finalize__*`, guard variables, `_GLOBAL__sub_I__`, and `_GLOBAL__D_a`. Study note: `constinit` still gets destructor registration here because destruction, not initialization, is nontrivial.

## `sources/llvm-project/clang/test/CodeGenCXX/alias-available-externally.cpp`
- Purpose: Ensures Clang does not generate aliases to `available_externally` definitions for instantiated destructors.
- Key points: template `String<CharT>` has hidden always-inline destructor, `extern template struct String<char>;`, and `Foo` derives from `String<char>`; the check requires a real `linkonce_odr` destructor definition for `Foo`. Study note: this is about linkage/materialization choices under optimization, not destructor semantics.

## `sources/llvm-project/clang/test/CodeGenCXX/align-avx-complete-objects.cpp`
- Purpose: Tests how overaligned AVX vector complete objects are allocated and accessed under `-fmax-type-align=16`, with different behavior before and after C++17 aligned new.
- Key points: `TestAlign` uses plain `__vector_size__(32)` type and expects ordinary `operator new` pre-C++17 versus aligned `operator new(size_t, align_val_t)` in C++17+; `TestAlign2` uses explicit `aligned(32)` typedef chains and expects 32-byte accesses. Risks/study notes: good example of the distinction between nominal vector width, explicit alignment attributes, and language-version-driven allocation selection.

## `sources/llvm-project/clang/test/CodeGenCXX/alignment.cpp`
- Purpose: Large regression suite for access and memcpy alignment inference across packed/aligned inheritance, bit-fields, virtual bases, and ABI-compat modes.
- Key points: `test0` checks bit-field load/store alignment for `B` and packed/aligned derived `C`, with behavior varying under `-fclang-abi-compat=6.0` versus latest; `test1` checks memcpy alignment when copying `Array` members from direct, virtual-base, and derived layouts. Risks/study notes: this file is mostly about how Clang infers safe access alignment from static type, offset, variable alignment, and ABI-compat settings; the PS4/PS5 triples intentionally follow old compatibility behavior.

## `sources/llvm-project/clang/test/CodeGenCXX/alloc-size.cpp`
- Purpose: Verifies that `alloc_size` attributes inform `__builtin_object_size` through ordinary functions, templates, member functions, default arguments, and cleanups.
- Key points: `my_malloc`, `my_calloc`, templated allocation helpers, member `C::my_malloc/my_calloc`, and `alloc_size_with_cleanups::my_malloc` all allow compile-time folding of object sizes; tests also show parameter indexing on member functions accounts for implicit `this`. Study note: the bodies are mostly unnecessary because the builtin relies on declarations plus `alloc_size` metadata.

## `sources/llvm-project/clang/test/CodeGenCXX/alloc-token-builtin.cpp`
- Purpose: Tests frontend lowering of `__builtin_infer_alloc_token`, both as an IR intrinsic with metadata and as a lowered constant token under different compiler modes.
- Key points: `test_builtin_*` covers scalar, pointer, struct-with-pointer, unknown-size, unevaluated, and template-instantiated cases; codegen mode emits `llvm.alloc.token.id.i64(metadata !{...})`, while lowering mode returns concrete IDs. Risks/study notes: important subtleties are metadata classification (`i1 true` for pointer-containing types), preservation of unevaluated operands, and sequencing around expressions like `my_malloc(++x, __builtin_infer_alloc_token(++x))`.

## `sources/llvm-project/clang/test/CodeGenCXX/alloc-token-pointer.cpp`
- Purpose: Sanitizer frontend test ensuring allocation calls get `!alloc_token` metadata inferred from the allocated pointee type.
- Key points: covers `malloc`, `new`, array new, `__builtin_operator_new`, casts, structs with pointer fields, classes with virtual pointers, `uintptr_t`, and atomic pointer-containing structs; metadata nodes encode type spelling plus “contains pointer” classification. Risks/study notes: inference follows destination type/cast context in several cases, and incomplete types are intentionally not supported.

## `sources/llvm-project/clang/test/CodeGenCXX/alloc-token.cpp`
- Purpose: Broader `-fsanitize=alloc-token` test for malloc-like libc calls, operator new variants, size-returning allocators, array new, and exception-path `invoke` sites.
- Key points: `test_malloc_like`, `test_operator_new*`, `test_new*`, `test_size_returning_new`, and `test_exception_handling_new` check metadata attachment on plain calls and invokes; `posix_memalign` is explicitly noted as unsupported. Risks/study notes: the file mixes C and C++ allocators and shows that metadata survives nothrow, aligned, array, and exceptional call forms.

## `sources/llvm-project/clang/test/CodeGenCXX/alloca-align.cpp`
- Purpose: Confirms stack allocations honor aggregate/member alignment, including temporary materialization and returned aggregates.
- Key points: `s0` contains a member aligned to 16, so temporaries in `f0`/`f1` require `alloca %struct.s0, align 16`; `f2` returns `s1` and checks its stack slot alignment is 2. Study note: this is a compact example of member-driven complete-object stack alignment.

## `sources/llvm-project/clang/test/CodeGenCXX/always_destroy.cpp`
- Purpose: Tests interaction between `-fc++-static-destructors` modes and the `[[clang::always_destroy]]` / `[[clang::no_destroy]]` attributes.
- Key points: ordinary globals/thread-locals may skip destructor registration depending on mode, but `always_destroy` forces `__cxa_atexit` or `_tlv_atexit`; `no_destroy` suppresses both; local statics inside `f()` are also covered. Study note: this file is about destructor registration policy, not object construction.

## `sources/llvm-project/clang/test/CodeGenCXX/amdgcn-automatic-variable.cpp`
- Purpose: Verifies AMDGCN automatic storage is placed in private address space `addrspace(5)` and bridged to generic pointers with `addrspacecast`.
- Key points: `func1` through `func7` cover locals, arrays, references passed to functions, class RAII with destructor calls, dead code after `return`, and `goto` into a scope; `explicit_private_address_space_ptr` checks explicit `opencl_private` pointer storage/loading. Risks/study notes: the test makes the private/generic pointer boundary explicit in IR and is useful for understanding AMDGPU stack lowering.

## `sources/llvm-project/clang/test/CodeGenCXX/amdgcn-func-arg.cpp`
- Purpose: ABI/codegen test for AMDGCN handling of nontrivial and large C++ function arguments across private and global address spaces.
- Key points: `A` shows indirect passing through private AS stack temporaries and ctor/dtor wrappers; `B` shows byref/byval-style passing for large aggregates; tests compare local objects versus globals (`addrspace(1)`), and reference arguments remain generic pointers after required casts. Study note: this file is valuable for studying how Clang splits “indirect argument”, “byval/byref”, and reference passing on AMDGCN.

## `sources/llvm-project/clang/test/CodeGenCXX/amdgcn-string-literal.cpp`
- Purpose: Tests AMDGCN address-space placement of string literals, global character arrays, and local array copies.
- Key points: string literals live in `addrspace(4)` constants; `g_str` is a global pointer in `addrspace(1)` initialized via `addrspacecast`; `g_array` is a mutable global array in `addrspace(1)`; local array initialization uses `llvm.memcpy` from a private constant. Study note: good snapshot of how AMDGPU distinguishes read-only literal storage from ordinary global arrays.

## `sources/llvm-project/clang/test/CodeGenCXX/amdgcn_declspec_get.cpp`
- Purpose: Checks `__declspec(property(get=...))` lowering on AMDGCN.
- Key points: `A::x` maps to static getter `_get_x`, `test()` loads `a.x` by calling `_ZN1A6_get_xEv`, and the temporary local still uses AS5 stack allocation and lifetime intrinsics. Study note: this is a property-access frontend lowering test, not an optimizer test.

## `sources/llvm-project/clang/test/CodeGenCXX/amdgpu-barrier-typeinfo.cpp`
- Purpose: Verifies RTTI emission for AMDGPU builtin type `__amdgpu_named_workgroup_barrier_t`.
- Key points: `typeid(__amdgpu_named_workgroup_barrier_t)` must emit a type name symbol and a `__fundamental_type_info` object. Study note: this file treats the target builtin as a fundamental C++ type for RTTI purposes.

## `sources/llvm-project/clang/test/CodeGenCXX/amdgpu-buffer-rsrc-typeinfo.cpp`
- Purpose: Same RTTI smoke test pattern for `__amdgpu_buffer_rsrc_t`.
- Key points: checks both `_ZTS...` type name string and `_ZTI...` typeinfo object using `__fundamental_type_info`. Study note: useful alongside the other AMDGPU typeinfo files to confirm builtin-resource types get RTTI support.

## `sources/llvm-project/clang/test/CodeGenCXX/amdgpu-float16.cpp`
- Purpose: Backend codegen test that `_Float16` arithmetic on AMDGPU uses native f16 instructions only on GPUs that support them.
- Key points: for `gfx803+`, `x+y`, `x-y`, `x*y`, and `x/y` should use `v_*_f16`; for `gfx701`, the `NOF16` checks expect f32 instruction sequences instead. Risks/study notes: this is assembly-level target-feature coverage, not LLVM IR checking.

## `sources/llvm-project/clang/test/CodeGenCXX/amdgpu-image-rsrc-typeinfo.cpp`
- Purpose: Minimal smoke test for RTTI/codegen with `typeid(__amdgpu_texture_t)`.
- Key points: the autogenerated check only asserts some matching output exists, so coverage is intentionally shallow compared with the other AMDGPU RTTI files. Study note: this is mostly a crash/regression guard.

## `sources/llvm-project/clang/test/CodeGenCXX/amdgpu-kernel-arg-pointer-type.cpp`
- Purpose: Ensures AMDGPU kernel pointer arguments and by-value aggregates preserve correct pointer/address-space typing without introducing bad `addrspacecast`s.
- Key points: `kernel1`/`kernel2` use plain pointers/references, `kernel3` mixes AS2 and AS1 pointers, `kernel4`/`kernel6` pass structs by indirect alias in `addrspace(4)`, and `kernel7` checks `__restrict` keeps `noalias`. Risks/study notes: this is about ABI typing for kernel entry points, especially where aggregate parameters contain pointers.

## `sources/llvm-project/clang/test/CodeGenCXX/annotate-type.cpp`
- Purpose: Confirms `[[clang::annotate_type]]` affects type annotations but not symbol mangling.
- Key points: both function `f` and template instantiation `g(S<int*>)` must mangle as if the annotations were absent. Study note: this is a pure name-stability test.

## `sources/llvm-project/clang/test/CodeGenCXX/anonymous-namespaces.cpp`
- Purpose: Checks internal-linkage mangling and emission for anonymous-namespace entities, including nested namespaces, classes, RTTI/VTT, and templates.
- Key points: globals `a/b/c/c2/D::d`, internal functions `foo` and `A::foo`, internal typeinfo artifacts for `X::E`, and `test2::A::B<C>::foo` all need internal names using `12_GLOBAL__N_1`. Risks/study notes: the `extern int a;` inside the anonymous namespace intentionally resolves to the internal `a`, illustrating linkage behavior.

## `sources/llvm-project/clang/test/CodeGenCXX/anonymous-union-member-initializer.cpp`
- Purpose: Regression suite for anonymous union/struct member initialization, pointer-to-member formation, copy/assignment, and constructor GEP paths.
- Key points: `rdar8818236::foo` forms a member pointer to anonymous-union field `c`; `A`, `PR7021::X`, `test2::A`, `PR10512::A`, `test3::A`, and other cases check ctor initialization of deeply nested anonymous members and memcpy-based copy operations. Risks/study notes: this file is mostly about correct field path resolution in codegen for anonymous aggregates.

## `sources/llvm-project/clang/test/CodeGenCXX/apple-kext-guard-variable.cpp`
- Purpose: Diagnostic test for Apple kext mode forbidding static local initialization that would require guard variables.
- Key points: `static int y = 0;` is fine, while `static int x = foo();` must be rejected with the expected error because kernel mode lacks guard-variable support. Study note: no IR is checked; the behavior is compile-time rejection.

## `sources/llvm-project/clang/test/CodeGenCXX/apple-kext-indirect-call-2.cpp`
- Purpose: Apple kext codegen regression for qualified virtual calls that must use specific vtable symbols instead of direct calls or the dynamic vptr.
- Key points: `FUNC`, `FUNC1`, `FUNC2`, and `FUNC3` call `A::abc`, `Base::abc`, `Derived2::efg`, and `D2::abc` through loaded function pointers from the qualified class vtables; vtables are checked for expected layout. Risks/study notes: this behavior is specific to kext mode and affects which vtables/functions must be emitted in the TU.

## `sources/llvm-project/clang/test/CodeGenCXX/apple-kext-indirect-call.cpp`
- Purpose: Similar Apple kext regression focused on qualified virtual calls through template bases and the resulting forced template method/vtable emission.
- Key points: `FUNC(Base*)` should load `Base::abc` from `_ZTV4Base`; `f(SubTempl<int>*)` qualified-calls `Templ::f()`, which forces `Templ<int>::f` and `Templ<int>::g` plus `_ZTV5TemplIiE` emission. Study note: outside kext mode these calls would usually be much simpler, so the file is specifically about kernel-mode indirect dispatch rules.

## `sources/llvm-project/clang/test/CodeGenCXX/apple-kext-indirect-virtual-dtor-call.cpp`
- Purpose: Apple kext regression for qualified virtual destructor calls and template-base destructor emission.
- Key points: `DELETE(B1*)` and `B1::D0` must dispatch via loaded dtor entries from `_ZTV2B1`; `f(SubTempl<int>*)` qualified-calls `Templ::~Templ()`, forcing template vtable slots and declarations for deleting destructors. Risks/study notes: destructor dispatch is split across `D1`/`D0` entries, which is the ABI detail under test.

## `sources/llvm-project/clang/test/CodeGenCXX/apple-kext-linkage.cpp`
- Purpose: Checks linkage adjustments under `-fapple-kext`.
- Key points: inline/local template code like `f`, `ident`, and `Derived` destructors/operators delete are internal, while explicit instantiation `template void bar<int>();` still gets external linkage. Study note: kext mode tightens linkage for many definitions to avoid unwanted kernel exports.

## `sources/llvm-project/clang/test/CodeGenCXX/apple-kext-no-staticinit-section.cpp`
- Purpose: Ensures global object initialization code in kext mode is not placed into the usual Mach-O `__TEXT,__StaticInit` section.
- Key points: global `foo a, b, c;` plus out-of-line destructor are enough to trigger init emission, and the test simply checks the forbidden section name is absent. Study note: this is a section-placement policy check.

## `sources/llvm-project/clang/test/CodeGenCXX/apple-kext.cpp`
- Purpose: Baseline Apple kext global constructor/destructor and destructor-attribute behavior test.
- Key points: global `test0::a` produces explicit `llvm.global_ctors/dtors` wrappers; `testBaseDestructor::D` checks that the base destructor `D2` is marked `alwaysinline` while `D1/D0` remain non-inlined. Risks/study notes: the key integration point is kext-specific global lifetime handling without `__cxa_atexit`.

## `sources/llvm-project/clang/test/CodeGenCXX/arm-cc.cpp`
- Purpose: Verifies ARM AAPCS lowering for nontrivial class parameters and return values.
- Key points: `foo(void*)` returning `SMLoc` uses `sret`, while `zed(SMLoc)` takes the class with `dead_on_return`; callers `bar` and `baz` exercise both. Study note: useful as a compact ABI reference for small nontrivial C++ objects on 32-bit ARM.

## `sources/llvm-project/clang/test/CodeGenCXX/arm-generated-fn-attr.cpp`
- Purpose: Checks that Clang-generated helper functions inherit ARM target-feature attributes, specifically with and without `+pacbti`.
- Key points: `thread_local Example var1`, external `var2`, and `noexcept testfn()` force emission of `__cxx_global_var_init`, `__tls_init`, `_ZTW4var1`, `_ZTW4var2`, and `__clang_call_terminate`; all must carry the same target feature string as user code. Study note: this guards against silently generating helpers with mismatched codegen attributes.

## `sources/llvm-project/clang/test/CodeGenCXX/arm-pcs.cpp`
- Purpose: Covers ABI selection for homogeneous float aggregates and `pcs("aapcs")` / `pcs("aapcs-vfp")` on ARM.
- Key points: `S` is an HFA of four floats; `variadic` proves variadic functions always marshal with base AAPCS despite `aapcs-vfp`; `foo`, `bar`, and `baz` compare register usage under hard, softfp, and soft float ABIs. Study note: the file exists because ABI selection bugs here are subtle and target-option dependent.

## `sources/llvm-project/clang/test/CodeGenCXX/arm-swiftcall.cpp`
- Purpose: Tests Swift calling-convention lowering on a convenient 32-bit target for C++ aggregates and empty structs.
- Key points: the `TEST(TYPE)` macro generates return/take/call triplets; checks cover empty structs, a nontrivial mixed aggregate split into scalar returns/params, and an indirect-by-address case for a type with a destructor. Risks/study notes: RISC-V runs are parse-only; the real lowering assertions are ARM-specific.

## `sources/llvm-project/clang/test/CodeGenCXX/arm-vaarg.cpp`
- Purpose: Verifies variadic extraction of empty structs on ARM does not dereference or load invalid storage.
- Key points: `take_args` performs `__builtin_va_arg(l, Empty)` and then `__builtin_va_arg(l, int)`; checks forbid loads of `%struct.Empty` while still requiring normal integer extraction. Study note: this is about safe lowering of zero-sized/empty C++ types in varargs.

## `sources/llvm-project/clang/test/CodeGenCXX/arm.cpp`
- Purpose: Broad APCS-GNU ARM regression suite covering constructors/destructors returning `this`, global dtors via `atexit`, array new/delete cookies, local static guards with EH cleanup, virtual delete, and over-aligned array cookies.
- Key points: `test1` checks C1/D1 return the `this` pointer; `test3`/`test4` cover array allocation/deallocation and sized delete; `test7`/`test8` cover guarded local statics with `__cxa_guard_*`; `test9` checks 16-byte cookie layout for over-aligned arrays. Risks/study notes: this file is essentially an ABI survey for old ARM C++ lowering and mixes several independent edge cases.

## `sources/llvm-project/clang/test/CodeGenCXX/arm64-constructor-return.cpp`
- Purpose: Confirms arm64 Darwin constructors follow the “return `this`” ABI pattern.
- Key points: `S::S()` initializes `iField`, and checks require `_ZN1SC1Ev` to return the incoming `this` after delegating to `_ZN1SC2Ev`. Study note: concise wrapper/base constructor ABI test.

## `sources/llvm-project/clang/test/CodeGenCXX/arm64-darwinpcs.cpp`
- Purpose: Compares default AArch64 ABI vs `-target-abi darwinpcs` for integer-extension and empty-struct passing.
- Key points: `test_extensions` checks `zeroext/signext` only under DarwinPCS; `test_empty(Empty)` takes no argument under DarwinPCS but takes a coerced `i64` otherwise. Study note: this file is a minimal ABI-difference probe rather than a full feature test.

## `sources/llvm-project/clang/test/CodeGenCXX/arm64-empty-struct.cpp`
- Purpose: arm64 DarwinPCS varargs regression for empty structs.
- Key points: `__builtin_va_arg(l, Empty)` must not generate GEP/load of a real object, while `int` extraction still uses normal `va_arg`. Study note: same safety concern as the ARM test, but for the Darwin arm64 varargs ABI.

## `sources/llvm-project/clang/test/CodeGenCXX/arm64-generated-fn-attr.cpp`
- Purpose: Ensures Clang-generated helper functions inherit AArch64 branch protection / pointer-authentication attributes.
- Key points: thread-local access and `noexcept` force generation of `__cxx_global_var_init`, `__tls_init`, TLS wrappers, and `__clang_call_terminate`; checks cover both `-mbranch-target-enforce -msign-return-address=all` and explicit `-fptrauth-*` modes. Study note: analogous to the ARM PACBTI test, but for AArch64 protection features.

## `sources/llvm-project/clang/test/CodeGenCXX/arm64.cpp`
- Purpose: arm64 Darwin regression suite for guard variables, POD/tail-padding rules, hidden RTTI encoding, and member-pointer representation.
- Key points: local static `A a` checks 64-bit guard handling; `test1` verifies ARM64 uses C++11 POD rules; `test2` checks hidden RTTI/type-name emission strategies; `test3` checks virtual member pointer encoding where the low bit marks virtual dispatch. Risks/study notes: this file is good for studying arm64-specific ABI differences from generic Itanium assumptions.

## `sources/llvm-project/clang/test/CodeGenCXX/arm64ec-vectorcall.cpp`
- Purpose: Diagnostic test for unsupported `__vectorcall` codegen on ARM64EC while still permitting distinct function types for declarations.
- Key points: declarations and overloads using `__vectorcall` types are accepted, but defining or calling actual `__vectorcall` functions (`f4`, `f5`) is expected to error. Study note: this protects STL/header compatibility without pretending the ABI is implemented.

## `sources/llvm-project/clang/test/CodeGenCXX/armv7k.cpp`
- Purpose: WatchOS/arm64_32 ABI regression mirroring some arm64 behavior: 64-bit guard vars, RTTI visibility handling, and varargs type details.
- Key points: local static `A a` checks guard acquire signature; `test1`/`test2` cover POD size and hidden RTTI forms; `whatsVaList(__builtin_va_list)` verifies the lowered type is based on `char*`. Study note: this file spans two related Apple watch ABIs and focuses on frontend IR conventions.

## `sources/llvm-project/clang/test/CodeGenCXX/array-construction.cpp`
- Purpose: Simple runtime-style CodeGen test for multidimensional automatic array construction.
- Key points: `main()` builds `xpto array[2][3][4]`; the check only ensures constructor calls are emitted, while the source prints values to make element sequencing easy to reason about. Study note: minimal coverage, mainly guarding that nested array construction does not regress.

## `sources/llvm-project/clang/test/CodeGenCXX/array-default-argument.cpp`
- Purpose: Verifies per-element default-argument temporary construction/destruction when building arrays of class type, including EH cleanup.
- Key points: `B b[5];` requires constructing a fresh temporary `A` for each `B(A = A())`; checks cover the loop, destruction of the temporary after each element, and cleanup of partially constructed arrays on exceptions. Risks/study notes: the subtlety is lifetime of the default-argument temporary, not array storage itself.

## `sources/llvm-project/clang/test/CodeGenCXX/array-operator-delete-call.cpp`
- Purpose: Tests that deleting arrays of trivial, nontrivial, virtual, and builtin element types calls the correct array delete runtime path.
- Key points: `COST` allocates `new S[3]`, `new V[4]`, and `new unsigned[10]`, then deletes them in the destructor; checks only pin `call void @_ZdaPv`. Study note: this is a coarse smoke test around array-delete call generation.

## `sources/llvm-project/clang/test/CodeGenCXX/array-pointer-decay.cpp`
- Purpose: Smoke test that string literals decay to `const char*` in a simple C++ call context.
- Key points: `g()` just calls `f("hello")`; no `FileCheck` assertions are present. Study note: the file mostly serves as a compile-only regression sentinel.

## `sources/llvm-project/clang/test/CodeGenCXX/array-value-initialize.cpp`
- Purpose: Regression test for value-initialization of primitive and aggregate array members, plus copying arrays of class types.
- Key points: `Foo` value-initializes `bar_`, `dbar_`, and `sbar_` and prints them; later `Stuff b = a;` checks copy semantics for a struct containing `Unit leafPos[1]` where `Unit` has user-defined ctors. Study note: useful for distinguishing zero-initialization of members from copy construction of array elements.

## `sources/llvm-project/clang/test/CodeGenCXX/asm.cpp`
- Purpose: Checks temporary and block-capture destruction around inline asm operand evaluation.
- Key points: in `bar`, the temporary from `foo(a)` must be destroyed after the asm call; in `TestTemplate::foo0`, destruction must occur between two asm statements; in `foo1`, the captured block copy of `A` must be destroyed at end of the enclosing scope. Risks/study notes: this is a lifetime-ordering test, not an asm semantics test.

## `sources/llvm-project/clang/test/CodeGenCXX/assign-construct-memcpy.cpp`
- Purpose: Tests when Clang uses `memcpy` for copy/move construction, assignment, and by-value passing, and how much of the object it copies.
- Key points: `foo` has tail padding; under `POD`, assignment/copy/move can copy all 24 bytes, while non-POD assignment uses only 17 bytes even though construction/byval still copy 24. Study note: the distinction is tail-padding legality for different operations, which directly affects emitted copy size.

## `sources/llvm-project/clang/test/CodeGenCXX/assign-operator.cpp`
- Purpose: Covers ordinary overloaded assignment plus synthesized copy assignment on aggregates with mixed trivial/nontrivial members.
- Key points: `x::operator=(int)` is exercised by `a = 1u`; `(i += j) = 17` ensures assignment operators return assignable lvalues; in `C`, synthesized assignment must call `A::operator=` but memcpy the array of `B` because `B`’s defaulted assignment is trivial. Study note: the last case is the interesting one for memberwise assignment strategy.

## `sources/llvm-project/clang/test/CodeGenCXX/assume_attr.cpp`
- Purpose: Verifies `[[omp::assume]]` strings merge correctly across redeclarations, definitions, class members, templates, and PCH replay.
- Key points: `foo`, `bar`, `baz`, `C` methods/statics, `template_func`, and `S<T>::method` all emit merged `"llvm.assume"` function attributes; later declarations after the definition do not always contribute the same way, which is part of the contract being checked. Study note: this is metadata propagation across redeclaration chains.

## `sources/llvm-project/clang/test/CodeGenCXX/atomic-align.cpp`
- Purpose: Ensures `__atomic_load` uses inline atomic IR rather than a libcall when alignment guarantees are strong enough.
- Key points: `m`, `bm.f2`, and `std::__addressof(m)` all have effective 8-byte alignment for `AM`, so `load atomic` is expected in `load1`, `load2`, and `load3`. Study note: the main dependency is alignment knowledge surviving through member access and helper functions.

## `sources/llvm-project/clang/test/CodeGenCXX/atomic-builtin-compound-assignment-overload.cpp`
- Purpose: Confirms compound assignments on `_Atomic unsigned` with enum RHS lower to atomic RMW operations in C++.
- Key points: `+=` becomes `atomicrmw add` and `|=` becomes `atomicrmw or`, across globals, references, and `volatile` references. Study note: this checks overloaded builtin selection rather than user-defined operators.

## `sources/llvm-project/clang/test/CodeGenCXX/atomic-dllexport.cpp`
- Purpose: Windows/MSVC ABI test ensuring synthesized special members of `dllexport` classes with atomic fields are themselves exported.
- Key points: `SomeStruct` contains `_Atomic(int) mData`; the implicitly generated copy assignment operator must be emitted with `dllexport`, and calling convention differs between 32-bit and 64-bit. Study note: this is a good example of attribute propagation to synthesized members.

## `sources/llvm-project/clang/test/CodeGenCXX/atomic-inline.cpp`
- Purpose: Checks inline lowering of `__atomic_*` operations on aligned 8-byte and 16-byte aggregates, including CPUs without `cx16`.
- Key points: `AM8` and `AM16` drive `load atomic`, `store atomic`, and `cmpxchg` on `i64`/`i128` in `load8/store8/cmpxchg8` and `load16/store16/cmpxchg16`; `core2` is checked separately. Study note: this focuses on frontend IR selection, not final backend lock-free legality.

## `sources/llvm-project/clang/test/CodeGenCXX/atomic.cpp`
- Purpose: Small regression file for atomic builtins inside templates and delegating constructor parameter handling of atomic types.
- Key points: `PR11411::Ptr<_Tp>::f` must emit `atomicrmw add` for `__sync_fetch_and_add`; `DelegatingParameter::S(_Atomic Z)` ensures delegating-constructor emission with an atomic aggregate parameter does not crash. Study note: both cases are crash/IR-shape guards for unusual atomic contexts.

## `sources/llvm-project/clang/test/CodeGenCXX/atomicinit.cpp`
- Purpose: Verifies initialization of atomic objects uses ordinary stores/constant data, while later assignment uses atomic operations where required.
- Key points: `A::v` stores atomically but `A::A(int)` initializes non-atomically; `__c11_atomic_init` is checked on class and `_Atomic(bool)` objects; `PR18097` compares dynamic global initialization of `_Atomic(X)` with constant-folded static initialization and `memcpy` of constexpr subobjects. Risks/study notes: the key distinction is initialization versus mutation, especially for globals and aggregate `_Atomic` wrappers.

## `sources/llvm-project/clang/test/CodeGenCXX/attr-annotate-constructor.cpp`
- Purpose: Crash regression for `[[clang::annotate]]` applied to a constructor.
- Key points: `Foo` has an annotated default constructor and a global instance `foo`; the file only needs to compile to LLVM IR. Study note: no behavior beyond “does not crash” is asserted.

## `sources/llvm-project/clang/test/CodeGenCXX/attr-annotate-destructor.cpp`
- Purpose: Checks annotation handling on destructors, including emission of `llvm.global.annotations`.
- Key points: `k::~k() __attribute__((annotate("")))` and `m() { k(); }` are enough to force annotation metadata emission; the check anchors on `@llvm.global.annotations`. Study note: this is partly a no-crash test and partly metadata-presence verification.
