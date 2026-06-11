## `sources/llvm-project/clang/lib/Headers/vecintrin.h`

This chunk is the latter part of Clang's s390/z vector intrinsic header. It exposes overloaded C/C++ vector APIs such as `vec_sral`, `vec_srl`, arithmetic helpers, floating-point conversion/rounding helpers, string/search intrinsics, and architecture-gated facilities for newer IBM Z vector extensions. Most definitions are `static inline` wrappers over `__builtin_s390_*`, preserving vector element types through casts.

Important symbols and patterns:
- Shift/slide APIs: `vec_sldw`, `vec_sldb`, `vec_srdb`, `vec_sral`, `vec_srab`, `vec_srl`, `vec_srb`.
- Arithmetic/reduction APIs: `vec_abs`, `vec_nabs`, `vec_max`, `vec_min`, `vec_addc`, `vec_adde`, `vec_addec`, `vec_subc`, `vec_sube`, `vec_subec`, `vec_avg`, `vec_sum`, `vec_sum2`, `vec_sum4`, `vec_checksum`.
- Multiply/GF APIs: `vec_gfmsum`, `vec_gfmsum_accum`, `vec_mladd`, `vec_mhadd`, `vec_meadd`, `vec_moadd`, `vec_mulh`, `vec_mule`, `vec_mulo`, `vec_msum`.
- Floating-point APIs: `vec_madd`, `vec_msub`, `vec_nmadd`, `vec_nmsub`, `vec_sqrt`, `vec_double`, `vec_float`, `vec_signed`, `vec_unsigned`, `vec_round*`, `vec_ceil`, `vec_floor`, `vec_trunc`, `vec_rint`.
- String/search APIs: `vec_cp_until_zero`, `vec_*_idx`, `vec_*_cc`, `vec_find_any_*`, `vec_search_string*_cc`.
- FP classification masks: `__VEC_CLASS_FP_*`.

Configuration is driven mainly by `__ARCH__`:
- `>= 12`: many single-precision FP operations, FP data-class testing, `vec_msum`, some float shift-byte overloads.
- `>= 13`: `vec_sldb`, `vec_srdb`, `vec_float`/`vec_signed`/`vec_unsigned` for float/int, string search intrinsics.
- `>= 14`: FP16 conversion/rounding macros.
- `>= 15`: 128-bit and long-long multiply/average extensions.

Dependencies are compiler-provided: s390 vector builtins, Clang vector extensions (`__vector`, `__bool`, `__builtin_convertvector`, `__builtin_shufflevector`), and local header macros such as `__ATTRS_o_ai` and `__constant_range`. The file ends by undefining its helper macros and emits `#error "Use -fzvector to enable vector extensions"` when vector extensions are unavailable.

Integration role: this is a target ABI/compiler interface layer. User code includes it to call portable-looking `vec_*` functions, while Clang lowers them directly to IBM Z vector builtins/instructions. The overload sets and macros are part of source compatibility, including many explicitly deprecated prototypes.

Risks and study notes:
- Many overloads rely on casts through `__vector unsigned char` or scalar `unsigned __int128`; mistakes here would silently alter lane interpretation.
- Macro wrappers like `vec_sldb`, `vec_srdb`, `vec_msum`, and `vec_fp_test_data_class` use `__typeof__` plus builtin dispatch, so argument evaluation and constant-range requirements matter.
- Deprecated prototypes are still present for compatibility; removing them would likely break existing code.
- Architecture guards are semantically important: exposing a wrapper on the wrong `__ARCH__` level could produce unsupported instruction selection.
- Several FP rounding helpers use immediate mode constants; comments note which operations may or may not trigger IEEE inexact exceptions.
