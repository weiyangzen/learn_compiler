# Research: sources/gcc/libgcc/config/avr/libf7/libf7.h

## Purpose
This header defines LIBF7’s public/internal C interface and the `f7_t` number representation. It combines type definitions, inline classifiers and primitive helpers, constant-access policy, function prototypes for every C and assembly module, and C++ compatibility glue.

## Important APIs/Data Structures
- Core representation:
  - `F7_MANT_BYTES`, `F7_MANT_BITS`, `F7_SIZEOF`.
  - `typedef struct f7_t { flags/sign/NaN/Inf bits; uint8_t mant[7]; int16_t expo; }`.
  - `typedef uint64_t f7_double_t`.
- Flag/classification macros: `F7_FLAG_*`, `F7_HAVE_Inf`, `f7_classify`, `f7_class_inf`, `f7_class_nan`, `f7_class_zero`, `f7_signbit`, `f7_set_sign`, `f7_set_nan`, `f7_set_inf`.
- Inline primitive helpers: `f7_clr`, `f7_copy`, `f7_copy_P`, `f7_copy_mant`, `f7_cmp_mant`, `f7_store_expo`, `f7_abs`, `f7_set_u16_worker`, `f7_set_u16`, `f7_set_s16`, `f7_set_eps`, `f7_set_1pow2`, `f7_set_u64`, `f7_set_s64`, `f7_set_double`, `f7_init`.
- Constant-access abstraction: `F7_PGMSPACE`, `f7_copy_flash`, `f7_const(...)`, and generated `extern` declarations from `libf7-const.def`.
- Full function prototype surface for conversions, comparisons, arithmetic, transcendental functions, in-place helpers, assembly primitives, and optional dump/output utilities.

## Control Flow
Most of the header is declarative, but it includes many always-inline helpers that form part of the operational contract. The file first sets up flags and host-header fallbacks, then defines `f7_t`, then provides inline classification and copying primitives backed by assembly entry points. It next exposes comparison and conversion helpers, chooses constant access strategy based on `USE_LPM`, and finally declares the larger arithmetic and transcendental API plus assembly-only support functions. In C++ mode it wraps everything in `extern "C"` and includes an additional class adapter header at the end.

## Dependencies
- Includes `f7-renames.h` and `asm-defs.h`.
- Depends on GCC/AVR extensions: inline asm, attributes, builtins like `__builtin_constant_p`, and AVR-specific call syntax.
- Replays `libf7-const.def` to declare constant objects in the correct memory space.
- Assumes matching implementations in `libf7.c` and `libf7-asm.sx`.

## Integration Points
- It is the central contract between LIBF7 C modules, assembly modules, wrapper generators, and any test/debug code.
- Inline asm bindings such as `f7_classify`, `f7_clr`, and `f7_copy` couple header-level convenience directly to assembly helper symbols.
- Constant declaration logic must match `libf7-constdef.h` object emission exactly.
- Alias/export policy from `f7-renames.h` means external callers see prefixed names while source uses stable `f7_*` identifiers.

## Risks
- The header blends public API, internal helper ABI, and target-specific inline asm; accidental edits can break source compatibility and binary correctness simultaneously.
- Inline helpers use hardcoded AVR register constraints, so they are sensitive to compiler behavior and calling convention assumptions.
- Constant-path branching on `USE_LPM` changes symbol names and accessors; mismatched compilation units would fail at link or runtime.
- There are prototypes explicitly marked “not implemented yet” (`f7_lrint`, `f7_lround`), which is an important interface caveat.

## Test/Build Signals
- The `_Static_assert` in `libf7.c` that checks `sizeof(f7_t)==10` depends on this header’s layout and is a critical consistency signal.
- Generated constant declarations from `libf7-const.def` confirm the header participates in the same multi-include data pipeline as the implementation.
- The abundance of inline-asm wrappers shows that a successful build must compile both C and assembler halves of LIBF7 together.
