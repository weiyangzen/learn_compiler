# Research: sources/binutils-gdb/gdb/i387-tdep.c

Source group: `group-000319-ddac29364462`
Grouped report: `Docs/researches/groups/group-000319-ddac29364462_research.md`

## `sources/binutils-gdb/gdb/i387-tdep.c`
- Purpose: x87/i387 register presentation and conversion logic, plus low-level marshalling between GDB regcache and FSAVE/FXSAVE/XSAVE memory layouts.
- Important symbols/configuration: printing helpers (`print_i387_value`, `print_i387_ext`, `print_i387_status_word`, `print_i387_control_word`), register conversion hooks (`i387_convert_register_p`, `i387_register_to_value`, `i387_value_to_register`), save-area handlers (`i387_supply_*`, `i387_collect_*`), XSAVE layout helpers (`i387_guess_xsave_layout`, `i387_fallback_xsave_layout`, `i387_xsave_get_clear_bv`), `i387_return_value`.
- The file encodes multiple binary layouts with explicit offset tables/macros: `fsave_offset`, `fxsave_offset`, AVX/AVX512/PKRU XSAVE offsets, and the `XSAVE_XSTATE_BV_ADDR` convention at byte 512.
- XSAVE handling is the most integration-heavy part: it uses `i386_gdbarch_tdep::xcr0` and `xsave_layout`, interprets delayed/lazy state via `xstate_bv`, synthesizes architectural zero/default values for uninitialized features, and updates `xstate_bv` only when collected register bytes differ from the backing XSAVE image.
- Dependencies: frame/register/value APIs, `target-float` conversion, `extract-store-integer`, `gdbsupport/x86-xstate.h`, and the numbering/macros from `i386-tdep.h` and `i387-tdep.h`.
- Integration role: this is the binary-format bridge between kernel/core-file register blobs and GDB’s abstract register model, including x87 status/control presentation, pseudo-format conversions for float values, and gcore-safe XSAVE rewriting.
- Risks: the code is offset- and size-sensitive, with CPU-vendor/layout heuristics for XSAVE (`2696`, `2440`, `2688`, `832`, `1088`) that must track real hardware/kernel formats; x87 tag-word reconstruction is lossy/synthetic in FXSAVE/XSAVE paths; mistakes in feature-bit handling can expose stale lazy state or clobber reserved bits.
- Study notes: the file divides naturally into three topics: human-readable x87 display, scalar float conversion through 80-bit extended precision, and save-area encoding/decoding. The `clear_bv` logic is crucial for understanding why GDB sometimes supplies zeros instead of raw XSAVE bytes.
