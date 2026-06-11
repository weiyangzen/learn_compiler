## `sources/llvm-project/clang/test/Headers/amdgcn_openmp_device_math.c`
- Purpose: OpenMP AMDGPU wrapper regression for `<math.h>/<cmath>` in both C and C++, checking that target-device math calls lower to OCML/LLVM IR with the expected AMDGPU local addrspace behavior.
- Notes: `test_math_f64`, `test_math_f32`, and `test_math_f32_suffix` show the key distinction: C unsuffixed float calls widen through `double` and call `__ocml_*_f64`, while C++ overload resolution and `sinf/cosf/fabsf/fmaf` stay in `f32`; risks are precision/lowering regressions and C vs C++ overload mismatches.

## `sources/llvm-project/clang/test/Headers/amdgcn_openmp_device_math_c.c`
- Purpose: Verifies integer `abs/labs/llabs` handling for AMDGPU OpenMP device code in C, using the OpenMP device wrapper path plus HIP runtime wrapper.
- Notes: `test_math_int`, `test_math_long`, and `test_math_long_long` expect inline sign-bit arithmetic rather than external libc calls; this is ABI-relevant because it proves device-safe lowering for integer math without host-library linkage.

## `sources/llvm-project/clang/test/Headers/amdgcn_openmp_device_math_constexpr.cpp`
- Purpose: Tests constant-initialized globals under AMDGPU OpenMP device compilation for `<cmath>` APIs and confirms emitted global-init functions use device-safe math lowering.
- Notes: Globals like `constexpr_fabsf_f32`, `constexpr_sinf_f32`, `constexpr_fma_f32`, `constexpr_min_f32`, and `constexpr_fmin_f32` differentiate direct LLVM intrinsic lowering (`fabs`, `fma`, `minnum/maxnum`) from calls that still route through named functions (`fmin/fmax`); useful study point for which wrappers are constexpr-folded vs runtime-initialized.

## `sources/llvm-project/clang/test/Headers/arm-acle-header.c`
- Purpose: Freestanding parse test for `<arm_acle.h>` across ARM/AArch64, Windows, Apple, C, and C++ modes.
- Notes: Minimal calls to `__nop`, `__dmb`, and `__wfi` ensure header declarations survive many front-end configurations and coexist with MSVC `<intrin.h>` when `_MSC_VER` is set; primary risk is target-conditional declaration drift.

## `sources/llvm-project/clang/test/Headers/arm-acle-no-direct-include.c`
- Purpose: Checks Windows/MSVC inclusion policy: `<intrin.h>` should expose ARM ACLE-style intrinsics without users including `<arm_acle.h>` directly.
- Notes: The preprocessor output check for `void __yield(void);` makes this a header-surface test, not an IR test; integration concern is avoiding duplicate or forbidden direct includes in MSVC mode.

## `sources/llvm-project/clang/test/Headers/arm-cde-header.c`
- Purpose: Syntax-only compatibility test for including both `<arm_cde.h>` and `<arm_mve.h>` on Armv8.1-M with CDE and MVE features enabled.
- Notes: No executable code; the test’s value is conflict detection among macro/type/intrinsic declarations across language standards and front-end modes.

## `sources/llvm-project/clang/test/Headers/arm-cmse-header-ns.c`
- Purpose: Negative test for non-secure CMSE availability on `thumbv8m.base-eabi` without `-mcmse`.
- Notes: `cmse_TT`/`cmse_TTT` remain usable, but `cmse_TTA`, `cmse_TTAT`, and their function-pointer forms must be undeclared; this documents feature gating in `<arm_cmse.h>` and guards against overexposing secure-only APIs.

## `sources/llvm-project/clang/test/Headers/arm-cmse-header.c`
- Purpose: Positive counterpart to the CMSE header gating test, built with `-mcmse`.
- Notes: `func` exercises all TT/TTT/TTA/TTAT variants for pointers and function pointers; integration role is proving `<arm_cmse.h>` exposes the full API only under the proper target mode.

## `sources/llvm-project/clang/test/Headers/arm-fp16-header.c`
- Purpose: Inclusion/parse coverage for `<arm_fp16.h>` across endian variants, multiple C/C++ standards, and freestanding sysroot-based builds.
- Notes: The file itself is empty beyond the include; the test is about header self-sufficiency and conditional definitions under `+fp16`, not runtime behavior.

## `sources/llvm-project/clang/test/Headers/arm-neon-header.c`
- Purpose: Broad inclusion test for `<arm_neon.h>` across old ARM Darwin, AArch64 LE/BE, many standards, and strict vector-conversion settings.
- Notes: Important configuration is `-flax-vector-conversions=none`, which pressures the header to use correct vector types without permissive implicit conversions; failure here usually means type-definition or overload pollution.

## `sources/llvm-project/clang/test/Headers/arm64-apple-ios-types.cpp`
- Purpose: ABI/type-layout conformance test for arm64 Apple iOS C++11 fundamental and libc-related types.
- Notes: `check_type`, `is_same`, and many `static_assert`s verify sizes/alignments plus `va_list`, `ptrdiff_t`, `size_t`, `rsize_t`, `max_align_t`, and `wint_t`; this is a pure front-end ABI contract test with high regression value.

## `sources/llvm-project/clang/test/Headers/builtins-header.c`
- Purpose: Sanity test that `<builtins.h>` is includable in freestanding PowerPC modes and does not break IR generation.
- Notes: The only check is the output triple, so the emphasis is header availability and include path wiring rather than any builtin expansion.

## `sources/llvm-project/clang/test/Headers/c11.c`
- Purpose: Standards-conformance test for C11 headers/macros in hosted, freestanding, modules, and MSVC-compat environments.
- Notes: Covers `stdnoreturn.h`, `stdalign.h`, `stddef.h`, `stdint.h`, `rsize_t`, `max_align_t`, and `RSIZE_MAX`; key study point is conditional availability based on `__STDC_WANT_LIB_EXT1__` and `__STDC_HOSTED__`.

## `sources/llvm-project/clang/test/Headers/c89.c`
- Purpose: Regression test for including `<xmmintrin.h>` in C89 mode on x86 Darwin with `__MM_MALLOC_H` predisabled.
- Notes: This isolates SSE header parsing from the problematic `mm_malloc.h` path; integration risk is accidental C99/C++ assumptions in legacy-mode intrinsic headers.

## `sources/llvm-project/clang/test/Headers/cpuid.c`
- Purpose: IR-lowering test for `<cpuid.h>` macros/functions on x86-32 and x86-64.
- Notes: `__cpuid`, `__cpuid_count`, and `__cpuidex` are expected to become inline asm with the correct RBX-preservation sequence on x86-64 and direct `cpuid` asm on i386; this is ABI-sensitive because register constraints must be exact.

## `sources/llvm-project/clang/test/Headers/crash-instantiated-in-scope-cxx-modules.cpp`
- Purpose: Crash/regression test for header units plus template/lambda instantiation scope handling under `-Werror=uninitialized`.
- Notes: `folly::tryTo`, `ExpectedHelper::then_`, and the lambda capturing `result` stress deserialization and local-instantiation scope bookkeeping; integration role is guarding Sema/module state, not semantics of the toy APIs.

## `sources/llvm-project/clang/test/Headers/crash-instantiated-in-scope-cxx-modules2.cpp`
- Purpose: Reproducer for module/header-unit crashes involving lambdas inside inline destructor/member definitions.
- Notes: `A::~A()` and `B::g()` both instantiate nested lambdas through template `f`; study focus is that local lambda declarations survive header-unit serialization.

## `sources/llvm-project/clang/test/Headers/crash-instantiated-in-scope-cxx-modules3.cpp`
- Purpose: PCH deserialization regression for deeply nested lambdas inside a template.
- Notes: `b<T>()` nests five lambdas and is instantiated by `foo`; this targets stability of deserialized local declaration scopes rather than codegen.

## `sources/llvm-project/clang/test/Headers/crash-instantiated-in-scope-cxx-modules4.cpp`
- Purpose: Module-map regression involving shared textual headers, lambdas inside virtual override bodies, and cross-module reuse.
- Notes: `CallbackUnaryHandler::RunHandler` contains a lambda over `call`, while `foo1` and `foo2` both use `foo.h`; risk area is duplicate/local declaration identity across multiple PCM consumers.

## `sources/llvm-project/clang/test/Headers/crash-instantiated-in-scope-cxx-modules5.cpp`
- Purpose: Another module crash/uninitialized-warning reproducer, using a shared helper header imported by two separate Clang modules.
- Notes: `vox::bitset::ForEachSetBit2` nests lambdas and local variables, then is instantiated from `sql_transform_builder.h`, `mock_resolver.h`, and `main.cc`; integration role is stress-testing scope deserialization across unrelated modules.

## `sources/llvm-project/clang/test/Headers/crash-instantiated-in-scope-cxx-modules6.cpp`
- Purpose: Regression for duplicated module use plus coroutine/lambda deserialization (`foo`, `bar`, `experiment_context`).
- Notes: `CoroutinePromise` deliberately captures `dummy_color` in a lambda inside a templated coroutine promise constructor, forcing declaration identity checks across module-loaded entities; this is a nuanced Sema/modules/coroutines interaction test.

## `sources/llvm-project/clang/test/Headers/cxx11.cpp`
- Purpose: C++11 conformance test for C headers in freestanding/modules mode.
- Notes: Ensures `<stdalign.h>` does not define `alignas/alignof` macros in C++, but still sets `__alignas_is_defined`/`__alignof_is_defined`; also checks `<stdint.h>` provides `SIZE_MAX`.

## `sources/llvm-project/clang/test/Headers/endian.c`
- Purpose: Compile-time validation of `<endian.h>` macros and byte-swap helpers on big- and little-endian PowerPC.
- Notes: Uses `_Static_assert` on `htobe*`, `htole*`, `be*toh`, and `le*toh`; strong study file for understanding constant-expression behavior of endian helpers.

## `sources/llvm-project/clang/test/Headers/float-aix.c`
- Purpose: AIX-specific float header regression.
- Notes: The lone assertion on `FLOAT_LOCAL_DEF` shows this test is about an AIX-only macro path in `<float.h>` via the local test include directory.

## `sources/llvm-project/clang/test/Headers/float-darwin.c`
- Purpose: Darwin `float.h` include-next regression under a fake sysroot.
- Notes: It validates both SDK-provided additions like `FLT_HAS_SUBNORM` and builtin-provided macros like `FLT_MAX`; useful for header layering study.

## `sources/llvm-project/clang/test/Headers/float.c`
- Purpose: Comprehensive standards-conformance test for `<float.h>` across C89/C99/C11/C23 and C++ modes, including finite-math diagnostics.
- Notes: Validates mandatory macro presence, ordering, builtin equivalence (`__FLT_*__` etc.), C23-only additions (`INFINITY`, `NAN`, `FLT_NORM_MAX`), and warning behavior under no-NaN/no-inf or finite-math options; this is one of the core header contract tests.

## `sources/llvm-project/clang/test/Headers/float16.c`
- Purpose: Verifies IEC 60559 half-precision macro exposure from `<float.h>` when `__STDC_WANT_IEC_60559_TYPES_EXT__` is requested.
- Notes: Checks `FLT16_*` macros against compiler builtins on AArch64; this is header-surface validation for optional extended floating types.

## `sources/llvm-project/clang/test/Headers/floatneeds.c`
- Purpose: Tests `__need_*` partial include behavior for `<float.h>` in normal and modules builds.
- Notes: `__need_infinity_nan` should expose only `INFINITY`/`NAN`, not `FLT_MAX`; the split-file layout makes the sequencing explicit and guards against modules leaking more names than the textual include path.

## `sources/llvm-project/clang/test/Headers/gpu_disabled_math.cpp`
- Purpose: Verifies that defining `__CLANG_GPU_DISABLE_MATH_WRAPPERS` bypasses wrapper libraries and lowers `sin` directly to LLVM intrinsics on AMDGPU and NVPTX CUDA device compilation.
- Notes: `foo(double)` is intentionally minimal; the important integration point is wrapper suppression, with AMDGPU still showing addrspace(5) locals while NVPTX does not.

## `sources/llvm-project/clang/test/Headers/gpuintrin.c`
- Purpose: Large IR contract test for `<gpuintrin.h>` across AMDGPU, NVPTX, and SPIR-V backends.
- Notes: `foo` exercises the full portable GPU builtin surface (`__gpu_num_blocks*`, thread/block ids, lane ops, ballots, shuffles, prefix scan, exit), and the checks validate backend-specific lowering to LLVM target intrinsics; this file is a key map from abstract header API to backend ABI.

## `sources/llvm-project/clang/test/Headers/gpuintrin_lang.c`
- Purpose: Language-mode coverage for `<gpuintrin.h>` across CUDA, HIP, OpenCL, OpenMP, SYCL, and even C89.
- Notes: `foo()` only calls `__gpu_thread_id_x`, but the emitted linkage/calling convention differs by mode (`dso_local`, `hidden`, `spir_func`, `sycl_external`); useful for understanding how the same header adapts to frontend dialect.

## `sources/llvm-project/clang/test/Headers/header-unit-common-cmp-cat.cpp`
- Purpose: Header-unit regression around `<compare>` and `std::__detail::__common_cmp_cat` when one imported unit also overloads `operator|`.
- Notes: The setup checks that importing two header units does not break common comparison category machinery or ODR handling in the global module fragment.

## `sources/llvm-project/clang/test/Headers/header_unit_preprocessed_output.cpp`
- Purpose: Ensures preprocessed output preserves header-unit imports in a form that can itself be compiled as a header unit.
- Notes: `bz1.h` imports `"bz0.h"` and the FileCheck asserts the import line survives preprocessing; this is a tooling/pipeline correctness test.

## `sources/llvm-project/clang/test/Headers/hexagon-audio-headers.c`
- Purpose: Tests Hexagon audio intrinsic availability differences between v67t and v68.
- Notes: `Q6_R_clip_RI` and `Q6_P_cround_PI` should lower to `llvm.hexagon.A7.*` on v67t but be undeclared on v68; this verifies CPU-feature gating in `hexagon_protos.h`.

## `sources/llvm-project/clang/test/Headers/hexagon-headers.c`
- Purpose: Positive coverage for general Hexagon intrinsic headers on v68 in C and C++.
- Notes: `Q6_P_abs_P`, `Q6_R_dmpoll`, and `Q6_R_dmpause` are checked against their LLVM intrinsics; the file ensures both scalar ALU and DMA-related macros are wired correctly.

## `sources/llvm-project/clang/test/Headers/hexagon-hvx-headers.c`
- Purpose: HVX vector intrinsic lowering test for both direct and umbrella include paths, and for 64B vs 128B HVX lengths.
- Notes: `Q6_Ww_v6mpy_WubWbI_h` on `HVX_VectorPair` must map to different intrinsic variants depending on vector length; this is ABI-relevant because the vector type width changes the IR signature.

## `sources/llvm-project/clang/test/Headers/hexagon-hvx-ieee-headers.c`
- Purpose: Feature-gating test for HVX IEEE floating-point intrinsics.
- Notes: `Q6_Vhf_vabs_Vhf` should exist only when `+hvx-ieee-fp` is enabled and lower to `llvm.hexagon.V6.vabs.hf.128B`; otherwise it must be undeclared.

## `sources/llvm-project/clang/test/Headers/hexagon-types-b0-conflict.c`
- Purpose: Regression for macro hygiene around `B0` when including `hexagon_types.h`.
- Notes: The test simulates the POSIX `termios.h` macro, verifies `B0` is restored after include, and in C++ checks the lowercase `b0()` vector accessor alias still works; this is a header-robustness test against macro collisions.

## `sources/llvm-project/clang/test/Headers/htm-header.c`
- Purpose: Ensures PowerPC HTM headers are safe to include and do not emit standalone code.
- Notes: The checks only confirm an otherwise-empty module with the target triple, implying all inline routines are `static`/header-only and inclusion has no codegen side effects.

## `sources/llvm-project/clang/test/Headers/import_header_unit_after_pragma.cpp`
- Purpose: Header-unit regression when a normal include with `#pragma GCC visibility` precedes a header-unit import.
- Notes: The `compare` header is textual and `bz0.h` includes it before import; this guards parser/module state around pragma handling.

## `sources/llvm-project/clang/test/Headers/int64-type.c`
- Purpose: Confirms `<stdint.h>` does not conflict with a user `typedef unsigned long long uint64_t;` on x86_64 Darwin.
- Notes: This is a simple namespace/type-compatibility regression, useful for checking exact typedef choice.

## `sources/llvm-project/clang/test/Headers/lasxintrin.c`
- Purpose: Syntax-only inclusion test for LoongArch LASX intrinsics with and without strict vector conversions and signed-char variation.
- Notes: No code is needed; the value is in verifying the header’s type system and conditional definitions remain parse-clean.

## `sources/llvm-project/clang/test/Headers/limits.cpp`
- Purpose: Standards and ABI validation for `<limits.h>` in C and C++ across normal, ARM64 Linux, and 16-bit-int AVR targets.
- Notes: Checks both values and expression types of limit macros, plus C23 width macros (`BOOL_WIDTH`, `INT_WIDTH`, `BITINT_MAXWIDTH`, etc.); strong study file for integer macro typing rules.

## `sources/llvm-project/clang/test/Headers/lit.local.cfg`
- Purpose: Local lit configuration that adds a `%clang_src_sema_dir` substitution.
- Notes: Integration role is test-driver plumbing: it exposes `clang/lib/Sema` paths to tests that need TableGen or source-directory access.

## `sources/llvm-project/clang/test/Headers/lsxintrin.c`
- Purpose: Syntax-only inclusion test for LoongArch LSX intrinsics under multiple vector-conversion and char-signedness modes.
- Notes: Like the LASX test, this primarily guards the header’s declarations and builtin bindings.

## `sources/llvm-project/clang/test/Headers/mm3dnow.c`
- Purpose: Deprecation and availability test for `<mm3dnow.h>`.
- Notes: On x86 targets the header should parse and emit deprecation warnings unless `_CLANG_DISABLE_CRT_DEPRECATION_WARNINGS` is defined; on non-x86 it should stay inert. `_m_prefetch` and `_m_prefetchw` force real declaration use.

## `sources/llvm-project/clang/test/Headers/mm_malloc.c`
- Purpose: IR-level sanity test for `<mm_malloc.h>`.
- Notes: `align_test` allocates with `_mm_malloc(1024, 16)`, checks pointer alignment, frees it, and expects the optimizer to fold the result to `true`; this proves the allocator contract is visible to the compiler.

## `sources/llvm-project/clang/test/Headers/ms-arm64-intrin.cpp`
- Purpose: MSVC-compatible ARM64 intrinsic lowering test.
- Notes: `__nop` and `_byteswap_{ushort,ulong,uint64}` are checked against `nop` asm and `llvm.bswap.*`; this is a small but ABI-important verification of `<intrin.h>` in Windows ARM64 mode.

## `sources/llvm-project/clang/test/Headers/ms-intrin.cpp`
- Purpose: Broad parse/type test for MSVC `<intrin.h>` across x86, x64, ARM, AArch64, and Arm64EC.
- Notes: Static asserts verify return and function-pointer types for control-register and MSR intrinsics, while `f()` forces inline-asm-based routines and `cpuid` helpers to parse; this is one of the main Windows header compatibility tests.

## `sources/llvm-project/clang/test/Headers/ms-no-wchar.cpp`
- Purpose: Confirms MSVC mode with `-fno-wchar` still makes `wchar_t` available through headers as a typedef rather than builtin type.
- Notes: Minimal but important for `/Zc:wchar_t-` compatibility.

## `sources/llvm-project/clang/test/Headers/ms-null-ms-header-vs-stddef.cpp`
- Purpose: Regression for interaction between MS-style `__null` annotations and `<stddef.h>`.
- Notes: It verifies that an empty macro definition of `__null` does not break parsing of annotated pointer types and does not interfere with `NULL`.

## `sources/llvm-project/clang/test/Headers/ms-wchar.c`
- Purpose: C-mode check for `_WCHAR_T_DEFINED` behavior after including `<stddef.h>` in MS compatibility mode.
- Notes: It asserts `_WCHAR_T_DEFINED` becomes set while `_NATIVE_WCHAR_T_DEFINED` does not; this is header macro contract coverage.

## `sources/llvm-project/clang/test/Headers/no-xend.cpp`
- Purpose: Inclusion regression for `<intrin.h>` after `<immintrin.h>` under a pushed `target("avx")` attribute.
- Notes: No code is emitted; this protects against xend/transactional-memory declaration conflicts introduced by per-function target attributes.

## `sources/llvm-project/clang/test/Headers/nvptx_device_cmath_functions.c`
- Purpose: OpenMP NVPTX device-wrapper test for C `<math.h>`/`<stdlib.h>` calls inside `#pragma omp target`.
- Notes: `sqrt`, `pow`, `modf`, `fabs`, and `abs` must lower to `__nv_*` device functions; integration depends on `__clang_openmp_device_functions.h` plus the host IR handoff file.

## `sources/llvm-project/clang/test/Headers/nvptx_device_cmath_functions.cpp`
- Purpose: Same NVPTX OpenMP device-wrapper test in C++ mode with `<cmath>`/`<cstdlib>`.
- Notes: The C++ checks additionally expect `noundef`; study point is overload resolution through C++ wrappers still landing on CUDA device entry points.

## `sources/llvm-project/clang/test/Headers/nvptx_device_cmath_functions_cxx17.cpp`
- Purpose: Repeats the previous C++ device math coverage under `-std=c++17`.
- Notes: This guards standard-version-specific wrapper behavior; no new symbols, but important for template/overload drift between language modes.

## `sources/llvm-project/clang/test/Headers/nvptx_device_math_complex.c`
- Purpose: Validates OpenMP NVPTX support code for C complex division/multiplication helpers.
- Notes: `test_scmplx` and `test_dcmplx` force emission of weak helpers like `__divsc3`, `__mulsc3`, `__divdc3`, `__muldc3`, with checks on `llvm.is.fpclass`, `copysign`, `fabs`, `logb`, and `__nv_scalbn*`; this is binary-tooling relevant because these runtime helpers must be device-safe.

## `sources/llvm-project/clang/test/Headers/nvptx_device_math_complex.cpp`
- Purpose: C++ complex counterpart to the C test, plus template math calls on `std::complex`.
- Notes: Besides checking emitted `__mul*`/`__div*` helpers, it ensures no unexpected non-OpenMP declarations appear and that templated `std::sin/cos/exp/atan/acos` on complex types remain device-legal.

## `sources/llvm-project/clang/test/Headers/nvptx_device_math_functions.c`
- Purpose: Combined C and C++ wrapper coverage for common device math functions on NVPTX.
- Notes: Similar to the earlier `cmath` tests, but explicitly compares C vs C++ IR signatures via `CHECK-C` and `CHECK-CXX`; useful when auditing wrapper ABI differences between languages.

## `sources/llvm-project/clang/test/Headers/nvptx_device_math_functions.cpp`
- Purpose: C++ OpenMP NVPTX device math wrapper test, duplicating the core `sqrt/pow/modf/fabs/abs` path.
- Notes: This version uses both openmp wrapper include directories; it is mostly a stable regression anchor for C++ mode.

## `sources/llvm-project/clang/test/Headers/nvptx_device_math_functions_cxx17.cpp`
- Purpose: C++17 variant of the common NVPTX device math wrapper test.
- Notes: Its role is version coverage, ensuring the wrapper surface stays stable under newer standard library overload sets.

## `sources/llvm-project/clang/test/Headers/nvptx_device_math_macro.cpp`
- Purpose: Checks that `std::fpclassify` macro/wrapper usage in NVPTX OpenMP device code lowers without spurious helper calls.
- Notes: `use_macro` expects only `llvm.fabs.f64`-style lowering and no extra calls; this catches macro-based classification regressions in the wrapper layer.

## `sources/llvm-project/clang/test/Headers/nvptx_device_math_modf.cpp`
- Purpose: Tests that both templated `std::modf` and plain `modf/modff` inside OpenMP target regions lower to CUDA device functions, not host overloads.
- Notes: The FileCheck specifically rejects mangled `modf` wrappers and wants `__nv_modf`/`__nv_modff`; this is a useful overload-resolution study case.

## `sources/llvm-project/clang/test/Headers/nvptx_device_math_sin.c`
- Purpose: Checks slow vs approximate transcendental selection for C NVPTX OpenMP device math under fast-math flags.
- Notes: `math()` should use `__nv_sinf`/`__nv_sin` normally, but `__nv_fast_sinf` for float when `-fgpu-approx-transcendentals -ffast-math` is present; this is a precision-policy regression test.

## `sources/llvm-project/clang/test/Headers/nvptx_device_math_sin.cpp`
- Purpose: C++ version of the slow/fast sin selection test.
- Notes: It verifies the same backend choice while also checking C++ `noundef`/fast-math IR attributes; risk is wrapper choice drifting between C and C++.

## `sources/llvm-project/clang/test/Headers/nvptx_device_math_sin_cos.cpp`
- Purpose: Confirms `std::sin/std::cos` and `sin/sinf` inside OpenMP target regions all map to CUDA device math entry points.
- Notes: The templated `test_sin_cos<T>` plus explicit target regions exercise both overload resolution and suffixed C APIs; checks also guard against accidentally calling host mangled wrappers.

## `sources/llvm-project/clang/test/Headers/nvptx_device_math_sincos.cpp`
- Purpose: Similar wrapper test for `sincos/sincosf`, including a local inline float overload that forwards to `sincosf`.
- Notes: This is a good study example of user-defined overloads coexisting with wrapper substitution; every path must still end at `__nv_sincos`/`__nv_sincosf`.

## `sources/llvm-project/clang/test/Headers/openmp-device-functions-bool.c`
- Purpose: Verifies AMDGPU OpenMP device wrappers do not accidentally depend on `<stdbool.h>` and correctly represent OCKL boolean parameters/results.
- Notes: `test_fdot2` proves `ockl_bool` becomes `i1` at call boundaries even though it is stored as `i8` locally, and the C-only `use_my_bool` confirms user enums named `false/true` still behave independently.

## `sources/llvm-project/clang/test/Headers/openmp_device_math_isnan.cpp`
- Purpose: Cross-backend OpenMP device test for `std::isnan` result shape and lowering under normal vs fast-math conditions.
- Notes: The file distinguishes backends and return conventions: NVPTX uses `__nv_isnan*` returning `i32`, SPIR-V may return `i1` or `i32` via named helpers, and AMDGPU may lower safely to `llvm.is.fpclass` or transform through integer comparisons under fast math; this is a subtle wrapper/semantic contract test.
