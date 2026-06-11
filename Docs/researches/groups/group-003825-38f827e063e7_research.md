## `sources/bpf-next/include/linux/zstd_lib.h`
- Purpose: kernel-visible Zstandard API header. It exposes one-shot, context-based, streaming, dictionary, frame-inspection, memory-estimation, and experimental compression/decompression interfaces.
- Important symbols/config:
  `ZSTD_VERSION_*` = `1.5.7`; `ZSTD_MAGICNUMBER`, dictionary/skippable-frame magic values; `ZSTD_COMPRESSBOUND`, `ZSTD_MAX_INPUT_SIZE`; error helpers `ZSTD_isError()`, `ZSTD_getErrorCode()`, `ZSTD_getErrorName()`.
  Core opaque types: `ZSTD_CCtx`, `ZSTD_DCtx`, `ZSTD_CDict`, `ZSTD_DDict`; stream aliases `ZSTD_CStream`, `ZSTD_DStream`; buffers `ZSTD_inBuffer`, `ZSTD_outBuffer`.
  Major enums: `ZSTD_strategy`, `ZSTD_cParameter`, `ZSTD_dParameter`, `ZSTD_ResetDirective`, `ZSTD_EndDirective`.
- Dependencies: `linux/types.h` for `size_t`, `linux/zstd_errors.h` for `ZSTD_ErrorCode`, and `linux/limits.h` for `INT_MAX` outside the static-only section.
- Integration role: this is the contract layer between callers and the zstd implementation. It also partitions “stable” APIs from `ZSTD_STATIC_LINKING_ONLY`/experimental APIs, including sequence-producer, frame-header parsing, static allocation, and low-level block/frame helpers.
- Risks:
  Sticky context parameters and dictionary state can persist across frames and surprise callers.
  Many deprecated APIs remain declared; mixing old and new entry points can reset or ignore advanced parameters.
  Experimental enum values are explicitly unstable.
  Frame metadata helpers warn that sizes from untrusted input must be bounded by the caller.
  Multi-threaded parameters are conditional on build support and may error/no-op otherwise.
- Study notes: the header is effectively two APIs in one file: stable API up to the first `#endif`, then static-only/experimental extensions. Several abstractions are aliases (`ZSTD_CStream == ZSTD_CCtx`, `ZSTD_DStream == ZSTD_DCtx`), so behavioral differences are API-level, not type-level.

## `sources/bpf-next/include/linux/zswap.h`
- Purpose: public kernel interface for zswap, the compressed swap cache layer.
- Important symbols/config:
  Global counter `zswap_stored_pages`.
  `struct zswap_lruvec_state` currently tracks `nr_disk_swapins` to penalize overshrinking during reclaim.
  Main hooks: `zswap_store()`, `zswap_load()`, `zswap_invalidate()`, `zswap_swapon()`, `zswap_swapoff()`, `zswap_memcg_offline_cleanup()`, `zswap_folio_swapin()`, `zswap_is_enabled()`, `zswap_never_enabled()`.
- Dependencies: `linux/types.h`, `linux/mm_types.h`, plus forward declarations for `struct lruvec`; relies on `folio`, `mem_cgroup`, `swp_entry_t`, `atomic_long_t`, and `ENOENT` from wider MM/kernel headers.
- Integration role: lets MM and swap paths call into zswap while compiling out cleanly when `CONFIG_ZSWAP` is disabled.
- Risks:
  The disabled-config stubs silently change behavior: store always fails, load returns `-ENOENT`, and enabled queries become constant false/true.
  Callers must tolerate both compiled-in and compiled-out semantics.
  `zswap_lruvec_state` is config-dependent, so consumers must not assume fields exist unconditionally.
- Study notes: the reclaim comment is the key behavioral clue here: zswap feeds back swapin history into shrinker decisions through per-`lruvec` accounting.

## `sources/bpf-next/include/linux/zutil.h`
- Purpose: internal zlib support header, not a public API. It defines core constants, utility typedefs, and an inline Adler-32 implementation.
- Important symbols/config:
  Typedefs `uch`, `ush`, `ulg`; block-kind constants `STORED_BLOCK`, `STATIC_TREES`, `DYN_TREES`; match bounds `MIN_MATCH`, `MAX_MATCH`; `PRESET_DICT`; checksum parameters `BASE`, `NMAX`; loop-unroll macros `DO1/2/4/8/16`.
  `zlib_adler32()` updates or initializes an Adler-32 checksum.
- Dependencies: `linux/zlib.h` for zlib types like `uLong`, `Byte`, `uInt`; `linux/string.h`; `linux/kernel.h`.
- Integration role: shared implementation support for in-kernel zlib code, especially checksum computation and compression-format constants.
- Risks:
  Header comment explicitly says applications must not use it.
  Macro-heavy checksum loop can be easy to misuse if copied elsewhere.
  `zlib_adler32()` treats `buf == NULL` as the initializer case and returns `1L`; callers must know that convention.
- Study notes: this file is intentionally small and foundational. The most relevant executable logic is the chunked Adler-32 loop, bounded by `NMAX` to avoid 32-bit overflow during accumulation.

## `sources/bpf-next/include/math-emu/double.h`
- Purpose: IEEE-754 double-precision layout and helper macro layer for the kernel software floating-point emulator.
- Important symbols/config:
  Format constants: `_FP_FRACBITS_D = 53`, `_FP_EXPBITS_D = 11`, `_FP_EXPBIAS_D = 1023`, `_FP_EXPMAX_D = 2047`, plus qNaN/implicit/overflow bit macros.
  `union _FP_UNION_D` maps native `double` to sign/exponent/fraction bitfields, with separate definitions for `_FP_W_TYPE_SIZE < 64` and `>= 64`.
  Public macro surface includes `FP_UNPACK_*_D`, `FP_PACK_*_D`, arithmetic/comparison macros like `FP_ADD_D`, `FP_DIV_D`, `FP_CMP_D`, and int conversion helpers.
- Dependencies: extensive reliance on surrounding math-emu infrastructure not shown here: `_FP_W_TYPE`, `_FP_W_TYPE_SIZE`, `_FP_DECL`, `_FP_UNPACK_CANONICAL`, `_FP_ADD`, `_FP_DIV`, `_FP_TO_INT`, `FP_INHIBIT_RESULTS`, endianness macros, etc.
- Integration role: specializes the generic soft-float engine for `double`, selecting one-word or two-word fraction handling depending on machine word size.
- Risks:
  Heavy dependence on preexisting macro environment means inclusion order and target configuration matter.
  Bitfield layout is endianness-sensitive.
  Packing/unpacking through unions and packed bitfields is ABI-sensitive and hard to reason about without the rest of math-emu.
- Study notes: this file is a format adapter, not the arithmetic core. The key design choice is whether a double significand is represented in one host word or split across two.

## `sources/bpf-next/include/math-emu/op-1.h`
- Purpose: one-word fraction primitives for the soft-float engine.
- Important symbols/config:
  Fraction declaration/access macros like `_FP_FRAC_DECL_1`, `_FP_FRAC_SET_1`, `_FP_FRAC_HIGH_1`.
  Shift/add/sub/compare helpers including sticky right shift `_FP_FRAC_SRS_1`.
  Raw pack/unpack macros `_FP_UNPACK_RAW_1*` and `_FP_PACK_RAW_1*`.
  Arithmetic kernels: `_FP_MUL_MEAT_1_*`, `_FP_DIV_MEAT_1_*`, `_FP_SQRT_MEAT_1`.
  Int conversion and cross-width conversion helpers.
- Dependencies: requires generic FP state fields (`X##_f`, `X##_e`, `X##_s`), host-word typedefs, `_FP_WFRACBITS_*`, `_FP_WORK_*`, `udiv_qrnnd`, and union types from format headers.
- Integration role: provides the low-level operations used when a floating format’s fraction fits in a single machine word.
- Risks:
  Macro arguments may be evaluated in subtle ways; callers must obey expected lvalue conventions.
  Division/multiplication variants assume availability of specific machine primitives or compiler behavior.
  Sticky-bit handling is correctness-critical for rounding.
- Study notes: this is the simplest execution backend. The raw unpack/pack macros expose the convention used across the emulator: split native values into sign/exponent/fraction fields, do canonical math elsewhere, then repack.

## `sources/bpf-next/include/math-emu/op-2.h`
- Purpose: two-word fraction primitives for soft-float operations.
- Important symbols/config:
  Two-limb storage via `X##_f0`/`X##_f1`; shift helpers `_FP_FRAC_SLL_2`, `_FP_FRAC_SRL_2`, sticky shift `_FP_FRAC_SRS_2`.
  Carry/borrow helpers through `__FP_FRAC_ADDI_2`, `__FP_FRAC_ADD_2`, `__FP_FRAC_SUB_2`, `__FP_FRAC_DEC_2`.
  Raw pack/unpack macros `_FP_UNPACK_RAW_2*`, `_FP_PACK_RAW_2*`.
  Arithmetic kernels for multiplication, division, square root, integer assembly/disassembly, and width conversion.
- Dependencies: same soft-float framework as `op-1.h`, plus multiword arithmetic helpers such as `add_ssaaaa`, `sub_ddmmss`, `umul_ppmm`, `udiv_qrnnd`, and possibly GMP-like `mpn_*` hooks for alternative algorithms.
- Integration role: backend for formats whose significand spans two host words; it is the likely companion for double precision on 32-bit hosts.
- Risks:
  Performance and correctness depend on target-provided low-level arithmetic macros.
  Multiple alternative algorithms exist; choosing or defining primitives incorrectly would break normalization/carry propagation.
  Some macro bodies use statement expressions/GNU extensions.
- Study notes: compared with `op-1.h`, this file introduces explicit multi-limb carry handling and several multiplication strategies, showing where target ports can tune the emulator.

## `sources/bpf-next/include/math-emu/op-4.h`
- Purpose: four-word fraction backend for higher-precision soft-float formats.
- Important symbols/config:
  Four-limb storage `X##_f[4]`; multiword shifts with sticky-bit preservation; compare/zero/overflow predicates.
  Raw pack/unpack helpers `_FP_UNPACK_RAW_4*`, `_FP_PACK_RAW_4*`.
  Large multiplication/division/square-root kernels and fallback add/sub/dec helpers (`__FP_FRAC_ADD_3/4`, `__FP_FRAC_SUB_3/4`, etc.).
  Width-conversion and integer assembly/disassembly macros.
- Dependencies: generic math-emu types/macros plus `op-8.h` for temporary 8-word products in multiplication.
- Integration role: supports emulated formats wider than two words and acts as the bridge to even larger temporaries during intermediate arithmetic.
- Risks:
  Very macro-dense and algorithmically intricate; easy place for carry/borrow or shift bugs.
  Comments already note prior breakage (“This one was broken too”), which is a maintenance signal.
  Some conversion macros are described by the authors as potentially dubious.
- Study notes: this file is more than storage helpers; it embeds full multi-limb arithmetic recipes. The explicit self-doubt in comments is worth remembering when tracing precision bugs.

## `sources/bpf-next/include/math-emu/op-8.h`
- Purpose: minimal eight-word fraction support used mainly as a temporary/intermediate representation for wider operations.
- Important symbols/config:
  Storage/access macros `_FP_FRAC_DECL_8`, `_FP_FRAC_HIGH_8`, `_FP_FRAC_LOW_8`, `_FP_FRAC_WORD_8`.
  Shift-left, shift-right, and sticky right-shift helpers for eight limbs.
- Dependencies: generic soft-float word/index types (`_FP_W_TYPE`, `_FP_I_TYPE`, `_FP_W_TYPE_SIZE`).
- Integration role: backing store for large intermediate products, especially from `op-4.h` multiplication paths.
- Risks:
  The file intentionally provides only a subset of operations; consumers must not assume full arithmetic support exists here.
  Correct sticky-bit propagation across eight limbs is essential for rounding correctness upstream.
- Study notes: this is an infrastructural helper, not a complete backend. Its comment explicitly says it exists mostly to give `op-4.h` what it needs.
