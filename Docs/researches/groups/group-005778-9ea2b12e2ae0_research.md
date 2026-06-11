## `sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/dynamic-cast.cpp`
Purpose: verifies that the relative-vtable ABI does not change `dynamic_cast` semantics for upcast, downcast, self-cast, or `void*` cast. Key expectations are that trivial casts fold to identity, downcast still lowers to `__dynamic_cast`, and `dynamic_cast<void*>` computes the top object by reading the negative vtable slot (`offset_to_top`) as `i32`. Dependencies are Clang IRGen, RTTI symbols (`_ZTI*`), and the runtime helper `__dynamic_cast`; the main risk is ABI drift in negative-slot layout or missed fast-path optimizations.

## `sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/inheritted-virtual-function.cpp`
Purpose: checks vtable layout when a derived class inherits a virtual without overriding it and adds a new one. `B`’s relative vtable must reference `A::foo` for the inherited slot and `B::bar` for the new slot, proving slot ownership is structural, not tied to the defining class. Integration-wise this exercises vtable emission plus dispatch through both `A*` and `B*`; the main risk is incorrect slot population when inheritance and addition coexist.

## `sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/inline-virtual-function.cpp`
Purpose: tests interaction between relative vtables and inline virtual members when the class still has a non-inline key function. `A::foo` is the key function, so the vtable must not be in a COMDAT, while inline `A::bar` being COMDAT should not perturb vtable/stub shape. This is a codegen ownership test: risk is coupling COMDAT decisions for methods to vtable linkage incorrectly.

## `sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/inlined-key-function.cpp`
Purpose: validates the opposite case, where the key function itself is inline-defined. That makes `_ZTV1A.local`, RTTI, type name, and proxy `linkonce_odr`/COMDAT so any TU with the inline definition may emit them. Integration role is ensuring ODR-friendly emission under the relative ABI; risk is duplicate or missing vtables due to wrong key-function classification.

## `sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/member-function-pointer.cpp`
Purpose: verifies member-function-pointer invocation under relative vtables. The important lowering is the virtual path: extract `(ptr, adjust)`, adjust `this`, detect virtual via low-bit encoding, then use `llvm.load.relative.i64` from the vtable instead of loading an absolute function pointer. This couples Itanium member-pointer representation with relative slot layout; risk is mis-decoding virtual bits or using absolute loads on relative tables.

## `sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/multiple-inheritance.cpp`
Purpose: checks relative vtable emission and dispatch for multiple inheritance. `C`’s vtable contains two sub-vtables, both pointing RTTI to `C`, with the secondary one carrying nonzero `offset_to_top` and a thunk `_ZThn8_N1C3barEv` for `B::bar` adjustment. Integration role is ABI coverage for secondary bases and thunked dispatch; risks are wrong secondary-base offsets, wrong thunk target, or incorrect `llvm.load.relative` offsets during calls.

## `sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/no-alias-when-dso-local.cpp`
Purpose: ensures Clang suppresses the `.local` private/hidden backing symbol when the public vtable is already `dso_local` due to hidden visibility. The default-visibility case emits `_ZTV1A.local` plus a public alias, while the hidden case emits only `_ZTV1A`. This is a visibility/linkage policy test; risk is redundant aliasing or illegal private linkage where COMDAT/visibility rules need direct symbol exposure.

## `sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/override-pure-virtual-method.cpp`
Purpose: checks relative-vtable encoding for pure virtual slots and derived overrides. `A`’s pure `foo` slot should be literal zero rather than referencing `__cxa_pure_virtual`, while `B`’s vtable should point to concrete overrides for both `foo` and `bar`. Integration role is preserving the pure-slot convention inside relative tables; risk is accidentally materializing runtime pure-virtual stubs or mis-encoding null relative entries.

## `sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/overriden-virtual-function.cpp`
Purpose: covers the standard derived-override case. `B`’s vtable must contain relative references to `B::foo` and `B::bar`, replacing the inherited `A::foo` slot. This is a baseline override-layout test; the main risk is stale base-method references surviving in derived tables.

## `sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/parent-and-child-in-comdats.cpp`
Purpose: tests cross-COMDAT emission when both base and derived classes only have inline virtual definitions. Both `A` and `B` get COMDAT-scoped functions, RTTI, proxies, and relative vtables, and `func()` forces both tables to be referenced. Integration role is ODR-safe multi-class emission under the relative ABI; risk is mismatched COMDAT grouping between methods, RTTI, and vtables.

## `sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/parent-vtable-in-comdat.cpp`
Purpose: validates a mixed case where only the parent vtable must be emitted in this TU and placed in COMDAT because `A` has no out-of-line key function. The file also checks RTTI/type-name emission and that inline `A::foo` is `linkonce_odr` COMDAT. Risk centers on ownership of base-class metadata when only parent instances are materialized.

## `sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/relative-vtables-flag.cpp`
Purpose: guards rollout behavior. On Fuchsia, default compilation should use the relative ABI, but passing `-fno-experimental-relative-c++-abi-vtables` must restore the classic `[ptr null, ptr RTTI, ptr func]` vtable layout. Integration role is flag plumbing, not semantics; risk is target-default or override handling regressing silently.

## `sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/relative-vtables-hwasan.cpp`
Purpose: checks that hidden backing vtables and RTTI proxies are marked `no_sanitize_hwaddress` under HWASan. This matters because the relative layout self-references the hidden local table, and instrumentation would corrupt those raw relative relationships. Integration spans IRGen plus sanitizer attribute propagation; risk is sanitizer rewriting of ABI-critical constants.

## `sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/simple-vtable-definition.cpp`
Purpose: baseline definition test for a simple single-virtual class under the relative ABI. It checks `.local` hidden storage, public aliasing, RTTI/type-name emission, and a COMDAT RTTI proxy used for relative reference materialization. Study note: this is the simplest reference file for understanding the “hidden local + public alias + relative i32 entries” pattern.

## `sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/thunk-mangling.cpp`
Purpose: confirms that virtual thunk mangling reflects the relative-vtable slot width. The expected thunk name uses `n12` rather than `n24` because slots are `i32`-based, so the encoded offset shrinks from three pointer-widths to 12 bytes. This is binary-compatibility-sensitive name generation; risk is link failures if thunk symbols retain absolute-layout offsets.

## `sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/type-info.cpp`
Purpose: validates RTTI and `typeid` behavior with relative vtables. Important symbols are `_ZTI*`, `_ZTS*`, RTTI proxies, `__cxa_bad_typeid`, and the negative vtable lookup via `llvm.load.relative.i32(..., -4)` to recover `type_info`. Integration role is ensuring the RTTI access path matches the relative layout; risk is bad negative offsets or proxy misuse breaking `typeid(*p)`.

## `sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/vbase-offset.cpp`
Purpose: checks thunk pointer adjustment for virtual bases under the relative ABI. The thunk `_ZTv0_n12_N7Derived1fEi` must load the virtual-base offset from a negative vtable slot as `i32`, then adjust `this` with that 32-bit value before tail-calling `Derived::f`. Risk is sign/width mismatch when converting classic pointer-sized offsets to relative-table `i32` slots.

## `sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/virtual-function-call.cpp`
Purpose: verifies the core dispatch lowering for a normal virtual call. `A_foo` must load the vtable pointer, use `llvm.load.relative.i32` at offset 0 to recover the target, and then call it. This is the minimal consumer-side test for relative tables; any regression here breaks all virtual dispatch.

## `sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/vtable-hidden-when-in-comdat.cpp`
Purpose: ensures COMDAT-emitted relative vtables are `hidden`, not `private`, so the symbol can still serve as a COMDAT key. The public-facing `_ZTV1B` remains an alias to `_ZTV1B.local`. This is a subtle linkage rule test; risk is choosing overly-restrictive visibility and making the COMDAT unusable to the linker.

## `sources/llvm-project/clang/test/CodeGenCXX/__null.cpp`
Purpose: smoke test for GNU C++ `__null` codegen. It verifies `__null` can initialize both pointer and integer objects at global and local scope without diagnostics or special lowering failures. Integration role is mostly parser/semantic-to-IR continuity; risk is treating `__null` as only pointer-typed or mishandling constant emission.

## `sources/llvm-project/clang/test/CodeGenCXX/aarch64-aapcs-zerolength-bitfield.cpp`
Purpose: validates AArch64 AAPCS struct layout rules around zero-length and anonymous bit-fields. The many `static_assert`s encode expected `offsetof`, `sizeof`, and `alignof` outcomes across `char`/`short`/`int`/`long` separators and mixed bit-field sequences. This is ABI-layout coverage, not runtime behavior; the risk is target layout drift that silently breaks C++ interop and binary compatibility.

## `sources/llvm-project/clang/test/CodeGenCXX/aarch64-arguments.cpp`
Purpose: checks PCS lowering for passing an empty struct by value on AArch64. `s0` should lower to a coerced `i64` argument in IR, reflecting ABI classification rather than source emptiness. It is a tiny but ABI-sensitive argument-passing test; risk is frontend assumptions about empty-class elision differing from the target PCS.

## `sources/llvm-project/clang/test/CodeGenCXX/aarch64-cxxabi.cpp`
Purpose: multi-topic regression test for AArch64-specific C++ ABI choices versus generic Itanium/AArch32. Covered points include key-function timing, 64-bit guard variables using only the low bit, member-function-pointer virtual discrimination via shifted `adj`, `va_list` mangling as `St9__va_list`, constructors not returning `this`, and use of `__cxa_atexit`. It integrates name mangling, object model, static initialization, and call ABI; this is a high-value study file because each subsection maps to a distinct ABI rule.

## `sources/llvm-project/clang/test/CodeGenCXX/aarch64-fmv-resolver-emission.cpp`
Purpose: verifies emission policy for function multiversioning resolvers (`ifunc`) on AArch64 C++. The key distinction is whether a `target_version("default")` definition exists, only a declaration exists, or neither exists, and whether the symbol is used; those combinations decide between `ifunc`, plain declaration, or nothing. Integration role is FMV symbol management and resolver synthesis; risk is wrong dispatcher visibility or missed declaration materialization causing unresolved calls.

## `sources/llvm-project/clang/test/CodeGenCXX/aarch64-mangle-neon-vectors.cpp`
Purpose: checks Itanium mangling for AArch64 NEON vector and polyvector builtin typedefs, including `mfloat8` forms. Each overload exists solely to force a mangled type spelling like `__Int8x8_t`, `__Poly16x4_t`, or `__Mfloat8x16_t`. This is binary-interface name coverage; risk is mangling regressions that break overload resolution across TUs/libraries.

## `sources/llvm-project/clang/test/CodeGenCXX/aarch64-mangle-sme-atts.cpp`
Purpose: validates mangling of SME function type attributes and caller attributes. Important symbols are the synthetic `__SME_ATTRS` encodings carrying streaming-mode, ZA/ZT0 in/out/preserve state, and agnostic markers, plus caller attributes like `__arm_locally_streaming`. Integration role is name mangling for attributed function pointers and attributed functions; risk is attribute loss or unstable numeric encodings in the mangled type payload.

## `sources/llvm-project/clang/test/CodeGenCXX/aarch64-mangle-sve-fixed-vectors.cpp`
Purpose: checks mangling for fixed-length SVE vector typedefs built from scalable types plus `arm_sve_vector_bits(N)`. The template wrapper `S<T>` forces the fixed-length type spelling `__SVE_VLSI...LjNEE` to appear in mangled names for several bit-width configurations. This is type-identity coverage across target vector lengths; risk is either dropping the fixed-length wrapper or encoding the wrong `N`.

## `sources/llvm-project/clang/test/CodeGenCXX/aarch64-mangle-sve-vectors-msvc.cpp`
Purpose: validates MSVC-style mangling for AArch64 SVE builtin types on Windows. The file covers raw scalable types and an aggregate tuple type (`__clang_svfloat64x4_t`) through template instantiation. Integration role is Windows ABI name generation rather than IR semantics; risk is cross-platform mangling parity bugs for Clang builtin vector types.

## `sources/llvm-project/clang/test/CodeGenCXX/aarch64-mangle-sve-vectors.cpp`
Purpose: exhaustive ABI/mangling and call-lowering test for AArch64 SVE scalable types and tuple types, with both current and `-fclang-abi-compat=17` behavior. The declarations enumerate scalar scalable types (`__SV*`) and tuple aggregates (`__clang_sv*`), while `foo()` forces all call paths, coercions, byval cases, and mangled names to appear in IR. This is a dense compatibility matrix; the main risks are silent name changes, tuple passing convention drift, or compat-mode regressions.

## `sources/llvm-project/clang/test/CodeGenCXX/aarch64-ms-mangle-mfp8.cpp`
Purpose: checks MSVC mangling for scalar `__mfp8` and NEON vector wrappers of `__mfp8` on AArch64 Windows. The overload set ensures distinct encodings for scalar, 8-lane, and 16-lane vector forms. Risk is incorrect treatment of `__mfp8` as an ordinary integer/float type in Microsoft mangling.

## `sources/llvm-project/clang/test/CodeGenCXX/aarch64-neon.cpp`
Purpose: smoke test that `arm_neon.h` intrinsics work correctly in C++ on AArch64/NetBSD-like targets. `test_vld1_p64` checks that `vld1_p64` lowers to the expected load instruction shape. Integration role is headers plus builtin lowering; risk is C++ header compatibility or target-specific intrinsic mapping regressions.

## `sources/llvm-project/clang/test/CodeGenCXX/aarch64-sve-fixedtypeinfo.cpp`
Purpose: verifies RTTI objects for fixed-length SVE typedefs created with `arm_sve_vector_bits(N)`. Every `typeid` use forces a `_ZTI9__SVE_VLS...` fundamental-type-info object paired with the matching `_ZTS...` name, across several vector widths and scalar categories. Integration role is RTTI identity for target-dependent vector-bit instantiations; risk is collapsing distinct fixed lengths into one type_info.

## `sources/llvm-project/clang/test/CodeGenCXX/aarch64-sve-typeinfo.cpp`
Purpose: checks RTTI/type-name emission for the raw scalable SVE builtin types and `__SVCount_t`. Each `typeid` must produce `fundamental_type_info` entries with the exact builtin-type name strings like `u10__SVInt8_t`. This is the scalable-type counterpart to the fixed-length test; risk is unstable builtin spelling or missing RTTI support for target-only fundamental types.

## `sources/llvm-project/clang/test/CodeGenCXX/aarch64-sve-vector-conditional-op.cpp`
Purpose: validates lowering of C++ conditional operators over SVE vector types after SROA. For integer and FP vectors, Clang should build vector compares, widen boolean masks where needed, and emit elementwise `select`; for `svbool_t` it uses a direct `<vscale x 16 x i1>` select. Integration role is frontend operator semantics on target vector builtins; risk is scalarization, wrong signed/unsigned compare choice, or incorrect mask conversion for non-bool vectors.
