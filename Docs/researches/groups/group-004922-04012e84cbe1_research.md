## `sources/llvm-project/clang/lib/Headers/__clang_hip_libdevice_declares.h`
- Purpose: declares the HIP/AMDGCN device-library surface that later wrapper headers call, mostly OCML math entry points plus a few OCKL and ASan helpers.
- Important symbols: `__PRIVATE_AS` for `opencl_private` pointers; large `__ocml_*` families for `f32`, `f64`, `_Float16`, and packed `__2f16`; `__ockl_fdot2`; device ASan hooks and `ASAN_POISON_MEMORY_REGION` / `ASAN_UNPOISON_MEMORY_REGION`.
- Dependencies/integration: optionally includes `hip/hip_version.h`; relies on `__device__`, `_Float16`, vector extension attributes, and Clang feature tests. This is a declarations-only ABI bridge consumed by HIP math/runtime wrappers.
- Risks/study notes: correctness depends on exact symbol names, pointer address spaces, and attributes (`const` vs `pure`) matching backend libraries; some declarations contain duplicated `__device__` attributes, which is harmless but worth noticing when auditing generated headers.

## `sources/llvm-project/clang/lib/Headers/__clang_hip_math.h`
- Purpose: implements device-side HIP/OpenMP AMDGCN math wrappers, mapping standard C/CUDA-like APIs and HIP intrinsics to OCML functions or AMDGCN builtins.
- Important symbols/config: `__DEVICE__`, `__FAST_OR_SLOW`, `__RETURN_TYPE`, and `__CLANG_GPU_DISABLE_MATH_WRAPPERS`; helper parsers `__make_mantissa_*` support `nan`/`nanf`; wrapper families cover float, double, rounded intrinsics, `min`/`max`, and host overloads gated by `__HIP_DEFINE_EXTENDED_HOST_MIN_MAX__` / `__HIP_DEFINE_MIXED_HOST_MIN_MAX__`.
- Dependencies/integration: depends on libdevice declarations from `__clang_hip_libdevice_declares.h`, AMDGCN builtins such as `__builtin_amdgcn_exp2f`, `__builtin_amdgcn_ldexpf`, and OpenMP thread-memory allocation pragmas for address-space-correct temporaries.
- Risks/study notes: several functions are explicit placeholders (`norm*`, `jn*`, `yn*`) using simple recurrences or scalar loops instead of library support; precision behavior changes materially under `__CLANG_GPU_APPROX_TRANSCENDENTALS__`; mixed host `min/max` overloads are intentionally off by default because signed/unsigned comparisons can silently change semantics.

## `sources/llvm-project/clang/lib/Headers/__clang_hip_runtime_wrapper.h`
- Purpose: compiler-injected umbrella wrapper that sets up HIP language attributes, device runtime allocation, and pulls in HIP device math/stdlib/cmath support.
- Important symbols/config: defines `__host__`, `__device__`, `__global__`, `__shared__`, `__constant__`, `__managed__`, cluster attributes, weak device `__cxa_pure_virtual`/`__cxa_deleted_virtual`, device `malloc`/`free`, and `__CLANG_HIP_RUNTIME_WRAPPER_INCLUDED__`.
- Dependencies/integration: gated by `__HIP__`; version-dependent behavior from `HIP_VERSION_MAJOR/MINOR`; pre-4.05 path uses `__HIP_ENABLE_DEVICE_MALLOC__`, newer path uses `__ockl_dm_alloc`/`__ockl_dm_dealloc`, with ASan-specialized allocators when enabled; includes `__clang_hip_libdevice_declares.h`, `__clang_hip_math.h`, `__clang_hip_stdlib.h`, and cmath/complex support.
- Risks/study notes: device allocation semantics change across HIP versions and sanitizer modes; the `nullptr` fallback macro includes a trailing semicolon, which is unusual and could be macro-fragile; RTC mode recreates basic libc macros/types locally, so namespace leakage is controlled via push/pop macros.

## `sources/llvm-project/clang/lib/Headers/__clang_hip_stdlib.h`
- Purpose: provides minimal device-side `abs`/`labs`/`llabs` only for C compilation, complementing the larger HIP math wrapper.
- Important symbols/config: `__DEVICE__` varies between HIP and OpenMP AMDGCN; implementations use sign-bit extraction and xor/subtract, not libcalls.
- Dependencies/integration: requires `__HIP__` or `__OPENMP_AMDGCN__`; includes `limits.h` for `CHAR_BIT`; skipped entirely in C++ because `__clang_hip_math.h` defines C++ overloads.
- Risks/study notes: header guard is malformed in the visible snippet because `__CLANG_HIP_STDLIB_H__` is checked but never defined; the bit-twiddling `abs` idiom can be implementation-sensitive at signed minimum values, so this is worth checking against target/compiler intent.

## `sources/llvm-project/clang/lib/Headers/__clang_spirv_builtins.h`
- Purpose: declares SPIR-V builtin-variable accessors and generic-to-address-space pointer cast helpers for SPIR-V/SYCL-style device code.
- Important symbols/config: address-space macros (`__global`, `__local`, `__private`, `__constant`, `__generic`), `__SPIRV_BUILTIN_ALIAS`, builtin queries like `__spirv_BuiltInGlobalInvocationId`, and overload sets for `__spirv_GenericCastToPtrExplicit_*` and inline `__spirv_GenericCastToPtr_*`.
- Dependencies/integration: relies on `__has_builtin(__builtin_spirv_*)` to decide whether aliasing to Clang builtins is available; `__SYCL_DEVICE_ONLY__` changes `__generic` handling.
- Risks/study notes: this file is ABI-shaping because address spaces are encoded in types; if builtin aliasing is unavailable, declarations remain but lose direct builtin mapping; the inline non-explicit cast helpers are simple C-style casts, so backend legality depends on target rules outside this file.

## `sources/llvm-project/clang/lib/Headers/__clang_spirv_libdevice_declares.h`
- Purpose: declarations-only layer for SPIR-V/OpenCL-style libdevice math and integer helper entry points.
- Important symbols: `_CLC_OVERLOAD` and `_CLC_CONSTFN` annotate a broad overload set of `__spirv_ocl_*` functions plus predicates like `__spirv_IsNan`, `__spirv_IsInf`, and `__spirv_IsFinite`.
- Dependencies/integration: uses C++ `extern "C"` or temporarily redefines `bool` in C mode; this is the symbol contract consumed by `__clang_spirv_math.h`.
- Risks/study notes: ABI depends on overloadability and exact scalar signatures; several operations expected in higher-level wrappers are absent here and therefore must be synthesized there; pointer-taking functions like `frexp`, `modf`, `remquo`, and `sincos` need exact calling convention/address-space compatibility.

## `sources/llvm-project/clang/lib/Headers/__clang_spirv_math.h`
- Purpose: provides SPIR-V/OpenMP SPIR-V device-side implementations of standard math APIs and CUDA-like intrinsics on top of `__spirv_ocl_*` entry points.
- Important symbols/config: `__DEVICE__`, `__CLANG_GPU_DISABLE_MATH_WRAPPERS`, intrinsic wrappers (`__fadd_*`, `__dadd_*`, `__saturatef`, `__sincosf`), full float/double math API surface, and local mantissa parsers for `nan`/`nanf`.
- Dependencies/integration: depends on `__spirv_ocl_*` and `__spirv_Is*` declarations; uses Clang builtins for signbit and some rounding; OpenMP SPIR-V gets `constexpr`/`nothrow` flavored wrappers instead of `__device__`.
- Risks/study notes: rounded-operation wrappers are approximated by applying `floor/ceil/trunc/rint` after arithmetic, which is not equivalent to true IEEE directed rounding for all intermediate cases; some functions are synthesized rather than delegated (`erfcx`, `norm*`, `powi`, `rcbrt`, `sincospi`), so precision and performance differ from native libdevice support; `rhypot` visibly returns `hypot`, not reciprocal hypot, which is a likely semantic hazard.

## `sources/llvm-project/clang/lib/Headers/__float_float.h`
- Purpose: defines `<float.h>`-style floating-point characteristic macros from Clang predefined macros, with special redefinition handling for hosted MinGW/MSVC/AIX environments.
- Important symbols/config: redefines `FLT_*`, `DBL_*`, `LDBL_*`, `DECIMAL_DIG`, C11/C23 extras like `*_TRUE_MIN`, `*_DECIMAL_DIG`, `*_HAS_SUBNORM`, `*_SNAN`, `*_NORM_MAX`, and optional IEC 60559 `FLT16_*` macros.
- Dependencies/integration: driven almost entirely by compiler predefined macros such as `__FLT_MAX__` and builtins like `__builtin_flt_rounds()` / `__builtin_nansf("")`; gating depends on language mode, hostedness, and vendor macros.
- Risks/study notes: this is standards- and platform-compatibility glue, so conditional exposure is the main thing to study; the initial undef block exists specifically to coexist with libc/vendor headers that predefine these macros differently.

## `sources/llvm-project/clang/lib/Headers/__float_header_macro.h`
- Purpose: defines the internal include guard marker `__CLANG_FLOAT_H` used by Clang’s modularized `<float.h>` assembly.
- Important symbols: only `__CLANG_FLOAT_H`.
- Dependencies/integration: no runtime content; this is header-assembly infrastructure.
- Risks/study notes: low logic risk, but these marker headers matter for modular/textual include choreography.

## `sources/llvm-project/clang/lib/Headers/__float_infinity_nan.h`
- Purpose: defines standard `INFINITY` and `NAN` macros using Clang builtins.
- Important symbols: `INFINITY` as `__builtin_inff()` and `NAN` as `__builtin_nanf("")`.
- Dependencies/integration: meant to slot into `<float.h>`/`<math.h>` style assembly after first undefining any prior definitions.
- Risks/study notes: intentionally targets C23 wording noted in comments; behavior is entirely builtin-driven, so portability is tied to Clang support.

## `sources/llvm-project/clang/lib/Headers/__stdarg___gnuc_va_list.h`
- Purpose: provides GCC-compatible `__gnuc_va_list`.
- Important symbols: typedef of `__builtin_va_list` to `__gnuc_va_list`, guarded by `__GNUC_VA_LIST`.
- Dependencies/integration: used by `<stdarg.h>` compatibility layers and by GNU-flavored headers expecting this internal alias.
- Risks/study notes: essentially ABI aliasing; correctness is determined by `__builtin_va_list` target layout.

## `sources/llvm-project/clang/lib/Headers/__stdarg___va_copy.h`
- Purpose: defines GNU extension macro `__va_copy`.
- Important symbols: `#define __va_copy(d, s) __builtin_va_copy(d, s)`.
- Dependencies/integration: supplements standard `va_copy` for GNU-compat headers.
- Risks/study notes: trivial wrapper, but needed so downstream code can key off GNU spellings without libc dependence.

## `sources/llvm-project/clang/lib/Headers/__stdarg_header_macro.h`
- Purpose: internal marker header for `<stdarg.h>` composition.
- Important symbols: `__STDARG_H`.
- Dependencies/integration: no behavior beyond guard setup.
- Risks/study notes: low risk; only meaningful in Clang’s split-header assembly model.

## `sources/llvm-project/clang/lib/Headers/__stdarg_va_arg.h`
- Purpose: defines `va_start`, `va_end`, and `va_arg`, with special handling for C23’s changed `va_start` form.
- Important symbols/config: `va_start(...)` maps to `__builtin_c23_va_start` for `__STDC_VERSION__ >= 202311L`, otherwise to classic `__builtin_va_start(ap, param)`; `va_end` and `va_arg` map to builtins.
- Dependencies/integration: central macro layer for `<stdarg.h>` across language revisions.
- Risks/study notes: C23 conditional is the key compatibility detail; this file deliberately does not define `va_copy`, which is split into separate fragments.

## `sources/llvm-project/clang/lib/Headers/__stdarg_va_copy.h`
- Purpose: defines standard `va_copy`.
- Important symbols: `#define va_copy(dest, src) __builtin_va_copy(dest, src)`.
- Dependencies/integration: pairs with `__stdarg_va_arg.h` and `__stdarg_va_list.h` in the assembled `<stdarg.h>`.
- Risks/study notes: trivial, but separation allows libc/header configurations to request just the needed fragment.

## `sources/llvm-project/clang/lib/Headers/__stdarg_va_list.h`
- Purpose: defines standard `va_list`.
- Important symbols: typedef of `__builtin_va_list` to `va_list`, guarded by `_VA_LIST`.
- Dependencies/integration: foundational `<stdarg.h>` type fragment.
- Risks/study notes: ABI-sensitive only through `__builtin_va_list`; otherwise straightforward.

## `sources/llvm-project/clang/lib/Headers/__stddef_header_macro.h`
- Purpose: internal marker header for `<stddef.h>` composition.
- Important symbols: `__STDDEF_H`.
- Dependencies/integration: no user-facing declarations here; it anchors split-header assembly.
- Risks/study notes: minimal logic.

## `sources/llvm-project/clang/lib/Headers/__stddef_max_align_t.h`
- Purpose: defines `max_align_t` with target/vendor-specific behavior.
- Important symbols/config: MSVC gets `typedef double max_align_t;`, Apple gets `long double`, and other targets get a struct aligned to both `long long` and `long double` to match GCC.
- Dependencies/integration: used by `<stddef.h>` and anything relying on maximum scalar alignment guarantees.
- Risks/study notes: alignment ABI is the whole point; platform branches are intentionally non-uniform to match existing ecosystems rather than a single abstract definition.

## `sources/llvm-project/clang/lib/Headers/__stddef_null.h`
- Purpose: defines `NULL`, including module-aware behavior for headers that request `__need_NULL`.
- Important symbols/config: C++ uses `__null` except on MinGW/MSVC where it uses `0`; C uses `((void*)0)`; guarded with `!__building_module(_Builtin_stddef)` logic.
- Dependencies/integration: designed to coexist with glibc/Linux header patterns and Clang modules.
- Risks/study notes: this is macro-compatibility glue, not just a simple definition; module mode changes the usual “undef and redefine later” behavior.

## `sources/llvm-project/clang/lib/Headers/__stddef_nullptr_t.h`
- Purpose: defines `nullptr_t` for C23 and selected MSVC-style C++ environments.
- Important symbols/config: in MSVC C++ mode, places `std::nullptr_t` in namespace `std` and re-exports it; in C23 mode, uses `typeof(nullptr)`.
- Dependencies/integration: guarded to behave textually when builtin headers are used in system modules.
- Risks/study notes: visible support is intentionally narrow; standard C++ generally gets `nullptr_t` elsewhere, so this file mainly patches specific integration cases.

## `sources/llvm-project/clang/lib/Headers/__stddef_offsetof.h`
- Purpose: defines `offsetof`.
- Important symbols: `#define offsetof(t, d) __builtin_offsetof(t, d)`.
- Dependencies/integration: module-aware textual behavior mirrors other `stddef` fragments.
- Risks/study notes: correctness relies on Clang builtin semantics, which is preferable to macro tricks for flexible array / non-POD edge cases.

## `sources/llvm-project/clang/lib/Headers/__stddef_ptrdiff_t.h`
- Purpose: defines `ptrdiff_t`.
- Important symbols: typedef of `__PTRDIFF_TYPE__`.
- Dependencies/integration: split `<stddef.h>` fragment with module-aware guard logic.
- Risks/study notes: simple alias; ABI follows compiler builtin type selection.

## `sources/llvm-project/clang/lib/Headers/__stddef_rsize_t.h`
- Purpose: defines `rsize_t`, the bounds-checking interfaces size type.
- Important symbols: typedef of `__SIZE_TYPE__` to `rsize_t`.
- Dependencies/integration: exposed only when assembling `<stddef.h>` with this fragment.
- Risks/study notes: minimal logic; relevance is standards/library conformance.

## `sources/llvm-project/clang/lib/Headers/__stddef_size_t.h`
- Purpose: defines `size_t`.
- Important symbols: typedef of `__SIZE_TYPE__`.
- Dependencies/integration: standard `<stddef.h>` building block with module-aware guard.
- Risks/study notes: straightforward ABI alias.

## `sources/llvm-project/clang/lib/Headers/__stddef_unreachable.h`
- Purpose: exposes a C-only `unreachable()` macro.
- Important symbols: `#define unreachable() __builtin_unreachable()`.
- Dependencies/integration: omitted in C++; module-aware textual behavior matches sibling headers.
- Risks/study notes: misuse is UB by design; this is a performance/diagnostic hint, not a runtime check.

## `sources/llvm-project/clang/lib/Headers/__stddef_wchar_t.h`
- Purpose: defines `wchar_t` for C or MSVC modes where native `wchar_t` is not enabled.
- Important symbols/config: typedef of `__WCHAR_TYPE__`; sets `_WCHAR_T_DEFINED` under `_MSC_EXTENSIONS`.
- Dependencies/integration: split `<stddef.h>` fragment with module-aware guard.
- Risks/study notes: target/vendor conditions matter because C++ usually treats `wchar_t` as a builtin type.

## `sources/llvm-project/clang/lib/Headers/__stddef_wint_t.h`
- Purpose: defines `wint_t`.
- Important symbols: typedef of `__WINT_TYPE__`, guarded by `_WINT_T`.
- Dependencies/integration: standard wide-character support fragment.
- Risks/study notes: trivial aliasing header.

## `sources/llvm-project/clang/lib/Headers/__wmmintrin_aes.h`
- Purpose: exposes AES-NI intrinsics for 128-bit AES round operations and key generation.
- Important symbols/config: `__DEFAULT_FN_ATTRS` adds `__target__("aes")` and `__min_vector_width__(128)`; functions `_mm_aesenc_si128`, `_mm_aesenclast_si128`, `_mm_aesdec_si128`, `_mm_aesdeclast_si128`, `_mm_aesimc_si128`; macro `_mm_aeskeygenassist_si128`.
- Dependencies/integration: must be included through `<wmmintrin.h>`; wrappers map directly to `__builtin_ia32_*` operations on `__m128i` / `__v2di`.
- Risks/study notes: instruction selection depends on target attributes embedded in the inline definitions; `_mm_aeskeygenassist_si128` is a macro because the immediate operand must stay compile-time constant.

## `sources/llvm-project/clang/lib/Headers/__wmmintrin_pclmul.h`
- Purpose: exposes carry-less multiplication intrinsic for PCLMULQDQ.
- Important symbols: macro `_mm_clmulepi64_si128(X, Y, I)` mapping to `__builtin_ia32_pclmulqdq128`.
- Dependencies/integration: must be included through `<wmmintrin.h>` and operates on `__m128i`.
- Risks/study notes: immediate operand `I` encodes lane selection, so misuse is easy; as a macro, argument typing/casting is visible and immediate-constant behavior is preserved.

## `sources/llvm-project/clang/lib/Headers/adcintrin.h`
- Purpose: exposes x86 carry-chain add/subtract intrinsics corresponding to `ADC` and `SBB`.
- Important symbols/config: `_addcarry_u32`, `_subborrow_u32`, plus `_addcarry_u64` and `_subborrow_u64` on `__x86_64__`; uses `__DEFAULT_FN_ATTRS` and `__INLINE` to get constexpr-capable C++ inline wrappers.
- Dependencies/integration: restricted to x86/x86_64; implemented via `__builtin_ia32_addcarryx_u32/u64` and `__builtin_ia32_subborrow_u32/u64`.
- Risks/study notes: pointer output parameter holds the arithmetic result while return value is carry/borrow; despite the header name, 32-bit add uses the `addcarryx` builtin, so backend lowering, not header spelling, determines the exact emitted instruction form.

## `sources/llvm-project/clang/lib/Headers/adxintrin.h`
- Purpose: exposes ADX add-with-carry intrinsics corresponding to `ADCX`.
- Important symbols/config: `_addcarryx_u32` and `_addcarryx_u64` under `__x86_64__`; `__DEFAULT_FN_ATTRS` forces `__target__("adx")`.
- Dependencies/integration: must be included via `<immintrin.h>`; wrappers call `__builtin_ia32_addcarryx_u32/u64`.
- Risks/study notes: only addition intrinsics are present in the visible file; target attribute gating is the critical integration detail because these wrappers can compile even when the TU’s global target lacks ADX, relying on per-function codegen support.
