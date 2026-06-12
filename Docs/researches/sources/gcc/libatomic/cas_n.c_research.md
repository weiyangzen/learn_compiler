# Research: sources/gcc/libatomic/cas_n.c

## Purpose
Provides the generic `libat_compare_exchange` implementation family used when target-specific code does not fully replace compare-and-swap for a given width. It is the shared fallback layer that chooses among builtin atomics, word-sized CAS loops, and lock/protection-based emulation.

## Important APIs/Data Structures
- `SIZE(libat_compare_exchange)` is the size-specialized entry point emitted through libatomic macros.
- `atomic_compare_exchange_n` is the preferred backend when a target header exposes a direct builtin-sized CAS.
- `atomic_compare_exchange_w` is the word-sized helper used for subword and word-width objects.
- `pre_barrier`, `post_barrier`, `pre_seq_barrier`, `post_seq_barrier`, `protect_start`, and `protect_end` come from `libatomic_i.h` plus host configuration headers.
- `UTYPE`, `UWORD`, `WORDSIZE`, `SIZE(MASK)`, and `SIZE(INVERT_MASK)` drive width-generic packing and alignment logic.

## Control Flow
The file is compiled with `LAT_CAS_N` defined so included headers can customize behavior for compare-exchange generation. If the target defines `atomic_compare_exchange_n`, the function forwards directly to that helper and maps the requested success memory model onto relaxed, acq_rel, or seq_cst fast paths. If only a word-sized CAS is available and `N <= WORDSIZE`, it aligns the containing word, computes a mask/shift for subword cases, loads the word, and retries a masked CAS loop until success or mismatch. If neither path is available, it serializes through `protect_start`/`protect_end`, compares the full object non-atomically under protection, and updates either memory or the expected-value slot.

## Dependencies
- `libatomic_i.h` for type macros, export helpers, memory-order helpers, and fallback infrastructure.
- Target `host-config.h` layers for barrier policy and protection primitives.
- Compiler builtins such as `__atomic_load_n` and any target-provided `atomic_compare_exchange_*` wrappers.

## Integration Points
This file is the common backend included after architecture headers decide whether `DONE` is already satisfied. Target-specific files such as the s390 CAS implementation include this file to reuse the generic path for widths they do not override. `EXPORT_ALIAS (SIZE(compare_exchange))` binds the internal helper to the exported `__atomic_compare_exchange_*`-style surface expected by libatomic clients.

## Risks
The subword CAS loop depends on correct mask/shift math and on the containing word being safely addressable; a target-specific `INVERT_MASK` mistake would silently corrupt neighboring bytes. The protection fallback gives seq_cst-style serialization but only through whatever locking or interrupt-masking primitive the host layer provides, so weak host implementations can break atomicity. The generic direct-builtin path ignores `fmodel` except for the generic word-sized fallback, which is intentional but easy to misread when auditing memory-order behavior.

## Test/Build Signals
Compile-time selection is driven by `DONE`, `N`, `WORDSIZE`, and whether target headers define atomic helper macros. Successful builds for multiple targets indicate that the generic file is meant to be included repeatedly under different macro environments. Good validation signals are width-specific libatomic compare-exchange tests, especially subword alignment cases and fallback configurations that force the protection path.
