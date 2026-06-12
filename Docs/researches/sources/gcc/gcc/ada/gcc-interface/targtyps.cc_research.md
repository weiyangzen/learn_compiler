# Research: sources/gcc/gcc/ada/gcc-interface/targtyps.cc

## Purpose

`targtyps.cc` provides the Ada front end with a functional interface to target-machine scalar sizes, alignment limits, endianness properties, and a few target-specific ABI quirks. It is the implementation side of the `get_target_*` declarations exposed in `gigi.h`, allowing Ada code to query GCC target configuration without directly depending on GCC macros.

## Important APIs/data structures

- Scalar size queries:
  - `get_target_bits_per_unit`
  - `get_target_bits_per_word`
  - `get_target_char_size`
  - `get_target_wchar_t_size`
  - `get_target_short_size`
  - `get_target_int_size`
  - `get_target_long_size`
  - `get_target_long_long_size`
  - `get_target_long_long_long_size`
  - `get_target_pointer_size`
- Alignment queries:
  - `get_target_maximum_default_alignment`
  - `get_target_system_allocator_alignment`
  - `get_target_maximum_allowed_alignment`
  - `get_target_maximum_alignment`
- Endianness and alignment-behavior queries:
  - `get_target_float_words_be`
  - `get_target_words_be`
  - `get_target_bytes_be`
  - `get_target_bits_be`
  - `get_target_strict_alignment`
  - `get_target_double_float_alignment`
  - `get_target_double_scalar_alignment`

There are no custom structs here. The key "data structures" are target macros and hooks from GCC, translated into Ada-facing `Pos` and `Nat` return values.

## Control flow

Each exported function is a thin adapter:

1. Read a GCC target macro or target hook result.
2. Apply Ada-specific normalization where needed.
3. Return the value in Ada-visible integer form.

Notable special cases:

- `get_target_wchar_t_size()` forces Ada wide characters to be at least `SHORT_TYPE_SIZE`, even if `WCHAR_TYPE_SIZE` is smaller.
- `get_target_long_size()` uses `ADA_LONG_TYPE_SIZE` when defined, otherwise falls back to C `LONG_TYPE_SIZE`.
- `get_target_long_long_long_size()` returns `TImode` width when the target supports it; otherwise it degrades to `LONG_LONG_TYPE_SIZE`.
- `get_target_system_allocator_alignment()` computes allocator alignment from `MALLOC_OBSERVABLE_ALIGNMENT` and `MALLOC_ABI_ALIGNMENT`, with fallback definitions when the observable macro is absent.
- `get_target_double_float_alignment()` and `get_target_double_scalar_alignment()` encode per-target exceptions where ports such as rs6000, i386, or sh intentionally cap default alignment under certain ABI or mode settings.

## Dependencies

- GCC target configuration macros and hooks from `tm.h`, `target.h`, and `tree.h`.
- Ada-facing typedefs and declarations from `ada.h`, `types.h`, `sinfo.h`, `ada-tree.h`, and `gigi.h`.
- Target hook `targetm.scalar_mode_supported_p` and mode constants like `TImode`.
- Build-time configuration macros such as `ADA_LONG_TYPE_SIZE`, `MALLOC_OBSERVABLE_ALIGNMENT`, `MAX_OFILE_ALIGNMENT`, `FLOAT_WORDS_BIG_ENDIAN`, `TARGET_ALIGN_NATURAL`, and `TARGET_ALIGN_DOUBLE`.

## Integration points

- Implements the `extern "C"` target-query API declared in `gigi.h`.
- Consumed by Ada front-end packages such as the one referenced in the file comment, `Get_Targ`.
- Feeds representation and alignment decisions elsewhere in the Ada back end, including logic that relies on maximum default alignment versus allocator-guaranteed alignment.
- Supplies values that influence `gigi` layout behavior, especially where stricter alignment requests trigger special representation machinery.

## Risks

- The file is a policy translation layer, not just a raw macro wrapper. Ada-specific normalizations such as widening `wchar_t` semantics or overriding long size can drift from other compiler components if not kept synchronized.
- Several branches are target-conditional and may be poorly covered on uncommon architectures or ABIs.
- Allocator-alignment logic is partly heuristic; the comment notes missing visibility into `__gnat_malloc`, so the current answer is intentionally limited to `malloc`-level guarantees.
- If GCC macro meanings or target hook contracts change, these wrappers may remain compilable while returning stale semantic values to Ada code.

## Test/build signals

- Build signal: these functions must satisfy the declarations in `gigi.h` and link into Ada front-end target-query code.
- Cross-target signal: Ada tests involving representation clauses, alignment attributes, wide characters, or 128-bit integer support implicitly depend on the values produced here.
- ABI signal: architectures with special double-alignment behavior or unusual allocator guarantees are the places most likely to surface regressions from this file.
