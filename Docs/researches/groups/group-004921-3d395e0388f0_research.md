## `sources/llvm-project/clang/lib/Headers/__clang_cuda_device_functions.h`
- Purpose: defines Clang-owned CUDA device wrappers for many legacy CUDA builtins that NVIDIA headers stopped providing directly in usable form, including votes, bit ops, atomics, conversions, fast math entrypoints, fences, clocks, and packed-video intrinsics.
- Key configuration: `__DEVICE__` expands to `static __device__ __forceinline__` for CUDA, or a host-compiler-friendly always-inline form for `__OPENMP_NVPTX__`; file is hard-gated to CUDA 9+ except OpenMP mode.
- Important symbols: thin wrappers like `__all`, `__ballot`, `__fAtomicAdd`, `__iAtomicCAS`, `__threadfence*`, `clock64`, plus `memcpy`/`memset` device shims. The `__prof_trigger` macro emits `pmevent`.
- Version split: for `CUDA_VERSION >= 9000 && < 9020`, packed vector ops (`__vabs2`, `__vadd4`, etc.) call `__nv_*` symbols; for `>= 9020`, Clang reimplements them with inline PTX plus helpers like `__bool2mask`, and includes a documented `ptxas` workaround in `__vmaxs2`.
- Dependencies: relies on prior declarations of `__nv_*` libdevice functions and `__nvvm_*` intrinsics, plus CUDA/OpenMP predefined macros. Several unsigned atomics are implemented by casting to signed intrinsic entrypoints.
- Integration role: this is the main device-side ABI compatibility layer used by `__clang_cuda_runtime_wrapper.h` to make Clang-generated CUDA source behave like NVCC-visible runtime/device headers.
- Risks/study notes: semantics depend heavily on CUDA version and architecture support; inline-PTX fallbacks are correctness-sensitive; pointer casts in atomic wrappers assume identical integer widths/layout; OpenMP mode intentionally omits some declarations like `clock()` and `memcpy`/`memset`.

## `sources/llvm-project/clang/lib/Headers/__clang_cuda_intrinsics.h`
- Purpose: supplies device intrinsic wrappers Clang wants as builtins or controlled inline PTX instead of CUDA’s stock headers, covering shuffles, sync collectives, cache-qualified loads/stores, `__ldg`, funnel shifts, address-space conversion, reductions, async copy, cluster intrinsics, and vector atomics.
- Key generators: `__MAKE_SHUFFLES` and `__MAKE_SYNC_SHUFFLES` create type-overloaded `__shfl*` / `__shfl*_sync` families for scalar integer/float types and bitcast-based `long long`/`double` support via `memcpy`.
- Version/arch gating: shuffle support is guarded on `__CUDA_ARCH__ >= 300`; `__ldg` and funnel shift on `>= 320`; sync/match intrinsics on CUDA 9+ with extra `>= 700` gating for `__match*`; cp.async/redux on CUDA 11 + `>= 800`; cluster and vector atomics on `>= 900`.
- Important low-level pieces: `__INTRINSIC_LOAD_FAMILY` / `__INTRINSIC_STORE_FAMILY` emit many `ld.global.<mode>` and `st.global.<mode>` wrappers (`ca/cg/cs/cv/lu`, `cg/cs/wb/wt`) using inline PTX and vector element unpacking.
- Dependencies: assumes CUDA vector types (`char2`, `float4`, `dim3`, `uint2`), builtins like `__nvvm_shfl_*`, `__nvvm_ldg_*`, `__nvvm_cp_async_*`, and helper predicates such as `__isShared`.
- Integration role: complements `__clang_cuda_device_functions.h` by exposing optimizer-friendly intrinsics that CUDA headers otherwise define with opaque asm or version-dependent gaps.
- Risks/study notes: many wrappers depend on exact alignment/layout assumptions for vector reinterpretation; inline PTX modes/clobbers must track PTX syntax closely; address-space cast helpers are ABI-sensitive; `__nv_associate_access_property` is explicitly a stub/pass-through.

## `sources/llvm-project/clang/lib/Headers/__clang_cuda_libdevice_declares.h`
- Purpose: provides missing declarations for libdevice entrypoints (`__nv_*`) so Clang can call them even when recent CUDA headers omit or hide them.
- Key configuration: `__DEVICE__` becomes `__device__` in CUDA mode, empty inside an OpenMP `begin assumes ext_spmd_amenable no_openmp` region for NVPTX OpenMP compilation.
- Important contents: a large extern "C" declaration surface for scalar math, fast-math variants, conversions, bit operations, vector-like packed ops, and special functions such as Bessel, error, norm, and transcendental routines.
- Version split: the packed vector intrinsics (`__nv_vabs2`, `__nv_vseteq4`, etc.) are only declared for `CUDA_VERSION >= 9000 && < 9020`, matching the implementation split in device wrappers.
- Integration role: foundational ABI contract used by both `__clang_cuda_math.h` and `__clang_cuda_device_functions.h`; without this file, those wrappers would have no visible callee prototypes.
- Dependencies: depends only on CUDA/OpenMP predefines and `CUDA_VERSION`; actual implementations live in libdevice / NVVM runtime, not here.
- Risks/study notes: declaration accuracy is critical because these are external device ABI symbols; any signature drift versus real libdevice would miscompile silently. This file is declaration-only and intentionally carries no fallback logic.

## `sources/llvm-project/clang/lib/Headers/__clang_cuda_math.h`
- Purpose: maps standard device math names (`sin`, `powf`, `nearbyint`, etc.) onto libdevice and selected builtins, replacing CUDA’s removed or unsuitable wrappers.
- Key configuration macros: `__CLANG_GPU_DISABLE_MATH_WRAPPERS` disables the whole overlay; `__FAST_OR_SLOW` chooses between fast and precise libdevice variants based on `__CLANG_GPU_APPROX_TRANSCENDENTALS__`; `__DEVICE__`/`__DEVICE_VOID__` adapt for CUDA vs OpenMP and pre-C++14 constexpr restrictions.
- Important behavior: most functions are one-line wrappers to `__nv_*`; fast paths are used for `cosf`, `log2f`, `logf`, `sinf`, `sincosf`, and `fdividef` under fast-math conditions.
- Notable correctness choices: `rint`/`rintf` intentionally use Clang builtins because `__nv_rint*` is called out as buggy; `nearbyint*` also uses builtins; `scalbln*` clamps `long` exponents against `INT_MAX/INT_MIN`.
- ABI/platform branches: `labs`, `lrint`, and related functions choose 32-bit or 64-bit conversion helpers based on LP64/Win64; OpenMP uses constexpr-capable signatures where possible.
- Integration role: this is the user-facing device `<math.h>/<cmath>` overlay included from the runtime wrapper after libdevice declarations are established.
- Risks/study notes: math semantics change under fast-math macros; disabling wrappers leaves libcalls to link-time resolution; wrappers assume libdevice availability and correct preinclude ordering from the runtime wrapper.

## `sources/llvm-project/clang/lib/Headers/__clang_cuda_math_forward_declares.h`
- Purpose: forward-declares many `__device__` math overloads before `<cmath>` so standard-library `constexpr` functions do not become implicit host+device overloads and block Clang’s CUDA-specific versions.
- Core mechanism: `__DEVICE__` is a `static __inline__` device declaration macro; the file declares overloads for integer, float, double, and some bool-returning classification helpers.
- Important namespace work: after global declarations, it re-exports them into the exact `std` namespace flavor selected by libc++ or libstdc++ (`_LIBCPP_BEGIN_NAMESPACE_STD`, `_GLIBCXX_BEGIN_NAMESPACE_VERSION`).
- Visible gaps/notes: explicitly omits `nexttoward`; comments note lack of `llround(double)` and a fake MSVC-only `long double fma` forward declaration needed for STL expectations.
- Integration role: included at the very top of `__clang_cuda_runtime_wrapper.h` before `<cmath>` and CUDA headers, making it a preventative compatibility layer rather than an implementation header.
- Dependencies: requires CUDA or HIP mode, and relies on standard-library namespace macros if present.
- Risks/study notes: namespace/macro mismatches with unexpected stdlib layouts would break overload pickup; because these are `static` forward declarations, consistency with later definitions matters.

## `sources/llvm-project/clang/lib/Headers/__clang_cuda_runtime_wrapper.h`
- Purpose: the central Clang CUDA compatibility shim, intended to be compiler `-include`d, that coerces NVIDIA’s headers into a form usable by Clang for both host and device compilation phases.
- High-level flow: includes forward math declarations early; temporarily defines `__CUDACC__`; preloads standard headers; probes `CUDA_VERSION`; rewrites macro state (`__CUDA_ARCH__`, `__CUDABE__`, `__CUDA_LIBDEVICE__`, `__host__`, `__forceinline__`) to expose the right branches of CUDA headers.
- Important compatibility hacks: sets fake `__CUDA_ARCH__=9999` during host-side inclusion, suppresses some CUDA include guards, remaps `nv_weak`, emulates `__nvvm_memcpy`/`__nvvm_memset`, undefines problematic `__cxa_*` macros, adds macOS `__signbitd`, and works around libstdc++/libc++ math header guards.
- Clang-owned injections: includes `__clang_cuda_libdevice_declares.h`, `__clang_cuda_device_functions.h`, `__clang_cuda_math.h`, `__clang_cuda_texture_intrinsics.h`, `__clang_cuda_intrinsics.h`, `__clang_cuda_cmath.h`, and `__clang_cuda_complex_builtins.h`; also redefines pure versions of `__isGlobal/__isShared/__isConstant/__isLocal`.
- Runtime ABI additions: declares device `vprintf`, `malloc`, `free`, `printf`, `__assertfail`, provides `std::malloc/free`, builtin-variable conversions to `dim3`/`uint3`, and (CUDA 9.2+) `__cudaPushCallConfiguration`.
- Integration role: this is the umbrella header that stitches CUDA’s shipped headers together with Clang’s replacement overlays, effectively defining the CUDA frontend environment seen by user code.
- Risks/study notes: extremely version-fragile by design; comments admit reliance on specific CUDA header internals. Macro push/pop discipline is critical, and small CUDA header changes can invalidate assumptions. Texture support is explicitly gated on C++11 for CUDA 9+.

## `sources/llvm-project/clang/lib/Headers/__clang_cuda_texture_intrinsics.h`
- Purpose: implements NVCC’s unusual built-in `__nv_tex_surf_handler` entirely in-header, translating texture/surface helper calls from CUDA headers into device-side inline PTX.
- Dispatch design: `__nv_tex_surf_handler` macro hashes the first string-literal opcode into a template tag (`__Tag<...>`), then dispatches through `__cuda_tex::__tex_fetch` to either texture fetch or surface read/write paths.
- Important infrastructure: constexpr helpers `__tex_len`, `__tex_hash_map`, `__tex_op_hash`; type traits `__TypeInfoT`/`__convert` for mapping destination vector widths; many macro generators (`__IMPL_S*`, `__SURF_READ*`, `__SURF_WRITE*`) instantiate large PTX wrapper families.
- Coverage: defines a broad matrix of `tex.*`, `tex.grad.*`, `tex.level.*`, sparse texture forms, `tld4` gather variants, plus surface `suld`/`sust` operations for 1D/2D/3D/layered/cubemap objects and many scalar/vector data types.
- Version/arch behavior: sparse texture support is only emitted for `__CUDA_ARCH__ >= 600`; legacy `texture<>`-reference conversion helpers exist only for `CUDA_VERSION < 12000`; functions live in an anonymous namespace to avoid RDC ODR collisions.
- Integration role: included first by the runtime wrapper before CUDA texture headers so those headers can call `__nv_tex_surf_handler` as if NVCC had provided it.
- Risks/study notes: this file is macro-heavy and tightly coupled to exact CUDA opcode spelling; the perfect-hash trick self-validates only if all known op strings remain collision-free. Several `switch (__comp)` dispatchers for gather variants have no visible default path, so invalid component indices would be undefined.

## `sources/llvm-project/clang/lib/Headers/__clang_hip_cmath.h`
- Purpose: HIP/OpenMP AMDGCN analogue of the CUDA cmath overlay, defining device-friendly math overloads and `std` imports for HIP compilation.
- Key configuration: `__DEVICE__`/`__CONSTEXPR__` differ between HIP and `__OPENMP_AMDGCN__`; host headers are skipped under `__HIPCC_RTC__`; OpenMP mode uses variant regions to work around system headers with non-conforming `isinf/isnan` return types.
- Important implementation pieces: direct wrappers for core functions (`abs`, `fma`, `frexp`, comparisons, classification, `pow(int)`); `_Float16` support via `__builtin_fmaf16` and `__ocml_pown_f16`; large macro-generated float overload set via `__DEF_FUN*`.
- C++ overload resolution: custom traits (`__hip_enable_if`, `__hip::is_integral`, `is_arithmetic`, `__promote`) drive template overloads so integer/mixed arithmetic calls resolve to the correct floating implementation without ambiguity.
- Namespace integration: for non-RTC, re-exports many functions into the active `std` namespace, with a guarded exception for `isinf`/`isnan` under libstdc++ due to known global-vs-std signature differences.
- Platform-specific additions: MSVC-only `<ymath.h>` compatibility defines `_Cosh`, `_Sinh`, `_Dtest`, `_FDtest`, etc., as device-callable overloadables.
- Risks/study notes: overload complexity is high and split across HIP, RTC, OpenMP, libc++, libstdc++, and MSVC cases; comments explicitly note unsupported `nexttoward` and partial `_Float16` trait coverage.
