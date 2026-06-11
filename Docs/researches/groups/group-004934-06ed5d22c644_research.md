## `sources/llvm-project/clang/lib/Headers/gfniintrin.h`
- **Purpose:** x86 GFNI wrapper header exposing Intel-style intrinsics for GF(2^8) affine transforms and byte-wise multiply. It is intentionally not standalone: it errors unless included through `<immintrin.h>`.
- **Important symbols/configuration:** `__DEFAULT_FN_ATTRS*` macros encode feature gating and vector width for each form:
  - `__DEFAULT_FN_ATTRS`: `gfni`, 128-bit
  - `__DEFAULT_FN_ATTRS_Y`: `avx,gfni`, 256-bit
  - `__DEFAULT_FN_ATTRS_VL128` / `VL256`: `avx512bw,avx512vl,gfni`
  - `__DEFAULT_FN_ATTRS_Z`: `avx512f,gfni`, 512-bit
  - `__DEFAULT_FN_ATTRS_Z_MASK`: `avx512bw,gfni`, 512-bit masked
  In C++11+ these wrappers are also `constexpr`.
- **API surface:** defines `_mm_*`, `_mm256_*`, and `_mm512_*` families for `gf2p8affineinv`, `gf2p8affine`, and `gf2p8mul`, plus AVX-512 mask and maskz variants. The affine forms are macros; the multiply forms are `static __inline__` functions.
- **Dependencies:** relies on vector types such as `__m128i`, `__m256i`, `__m512i`, mask types, zero constructors, and Clang x86 builtins like `__builtin_ia32_vgf2p8affineqb_*`, `__builtin_ia32_vgf2p8mulb_*`, and `__builtin_ia32_selectb_*`. Availability is additionally gated by `__AVXINTRIN_H`, `__AVX512BWINTRIN_H`, and `__AVX512VLBWINTRIN_H`.
- **Integration role:** this is a frontend compatibility layer translating public intrinsic names into target-specific builtins with the exact codegen features attached, so users can call GFNI operations without manually writing target attributes or builtin names.
- **Risks:** immediate operand `I` is forcibly cast to `char`, so out-of-range constants truncate silently. The macro-based wrappers can be less debugger-friendly than the inline functions. There is also a visible cleanup asymmetry: `__DEFAULT_FN_ATTRS_Z_MASK` is defined but not `#undef`’d at the end, unlike the other attribute macros.
- **Study notes:** the naming pattern is very regular: base operation, vector width prefix, then optional `mask`/`maskz`. The masked forms are implemented as “compute full result, then select with builtin mask merge,” which is useful when tracing lowering.

## `sources/llvm-project/clang/lib/Headers/gpuintrin.h`
- **Purpose:** portable GPU helper header that normalizes lane, block, thread, shuffle, scan, and match operations across GPU backends. The comments explicitly position it for OpenMP, HIP, CUDA, and OpenCL source.
- **Important symbols/configuration:** `_DEFAULT_FN_ATTRS` becomes `__attribute__((device))` under HIP/CUDA and empty otherwise. Backend selection is compile-time:
  - `__NVPTX__` → `<nvptxintrin.h>`
  - `__AMDGPU__` → `<amdgpuintrin.h>`
  - `__SPIRV__` → `<spirvintrin.h>`
  - otherwise error unless `_OPENMP` is defined
  It also declares OpenMP target/variant regions and defines `__gpu_kernel` plus dimension constants `__GPU_X_DIM`, `__GPU_Y_DIM`, `__GPU_Z_DIM`.
- **API surface:** thin wrappers for grid/block/thread queries, first-lane helpers, 64-bit and floating-point “read first lane,” indexed shuffles, macro-generated prefix/suffix scans, and lane-wide reductions for add/and/or/xor/min/max/minnum/maxnum. `__gpu_match_any_*` and `__gpu_match_all_*` are provided unless the target header predefines implementation guards.
- **Dependencies:** expects the target-specific headers to provide primitives such as `__gpu_num_blocks_x`, `__gpu_lane_id`, `__gpu_num_lanes`, `__gpu_read_first_lane_u32`, `__gpu_shuffle_idx_u32`, and `__gpu_ballot`. It also depends on Clang builtins including `__builtin_bit_cast`, `__builtin_ffsll`, `__builtin_ctzg`, `__builtin_clzg`, `__builtin_elementwise_minnum`, and `__builtin_elementwise_maxnum`.
- **Integration role:** this header is the common abstraction layer above backend intrinsics. It lets frontend/runtime code express subgroup-style operations once, while backend headers supply the hardware-specific primitives.
- **Risks:** the code assumes a nonzero active lane mask in several places; for example `__gpu_first_lane_id(0)` yields `__builtin_ffsll(0) - 1`, which underflows into a large `uint64_t`. More importantly, `__gpu_shuffle_idx_u64` explicitly truncates `__lane_mask` to `uint32_t`, which is a visible correctness risk on 64-lane targets. The generated scan/reduction logic is macro-heavy, so stepping and diagnostics will be harder than with handwritten functions.
- **Study notes:** `__DO_LANE_OPS` is the core generator. For each operation/type pair it emits three functions: suffix scan, prefix scan, and a lane-wide result helper that reads the first lane after a suffix scan. The `match_any` implementation is iterative and ballot-driven rather than using a single dedicated backend builtin.

## `sources/llvm-project/clang/lib/Headers/hexagon_circ_brev_intrinsics.h`
- **Purpose:** Hexagon-specific intrinsic wrapper header for circular-buffer and bit-reversed memory accesses, with an additional HVX-only masked store block. The comments map each macro to assembly syntax, prototype, instruction type, and execution slots.
- **Important symbols/configuration:** the public surface is mostly `Q6_*` macros such as `Q6_circ_load_update_D`, `Q6_circ_store_update_W`, `Q6_bitrev_load_update_H`, and `Q6_bitrev_store_update_B`. Lower down, `HEXAGON_circ_*` and `HEXAGON_brev_*` names are simple aliases to compiler builtins like `__builtin_circ_ldd` and `__builtin_brev_stw`. The HVX section is gated by `__HVX__`.
- **Dependencies:** includes `<hexagon_protos.h>` and `<stdint.h>`. All functionality depends on Hexagon builtins for circular and bit-reversed loads/stores; HVX masked stores additionally depend on `__BUILTIN_VECTOR_WRAP(__builtin_HEXAGON_V6_...)`.
- **Integration role:** this is a very thin ABI-adjacent frontend layer over Hexagon instructions. The macros preserve instruction-shaped calling patterns and encode buffer parameters into the immediates expected by the backend builtins.
- **Visible implementation details:** circular access macros scale `incr` by element width and pack `K` plus `bufsize` into a control word via shifts. Bit-reverse access macros derive the builtin argument from `1 << (16 - (log2bufsize + element_shift))`. Most load macros both write a destination object and update the pointer variable.
- **Risks:** these are macros, not inline functions, so they require lvalue-style arguments and mutate `ptr` directly. That makes expressions with side effects unsafe. Several encodings have no local validation: `(K-1)` / `(K-2)` can underflow, and the bit-reverse shift expression can go negative if `log2bufsize` is too large, which would be undefined in C. The documented “prototype” comments also look function-like, but the actual API semantics are macro-by-reference for `dest` and `ptr`.
- **Study notes:** the file is useful as an instruction map: the comment blocks tell you exactly which assembly form each macro is meant to represent. The HVX-only tail is separate from the circular/bit-reverse logic and only exposes masked vector stores, not loads.
