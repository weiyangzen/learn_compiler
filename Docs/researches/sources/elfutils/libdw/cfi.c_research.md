# Research: sources/elfutils/libdw/cfi.c

Source group: `group-004709-a20ba873e667`
Grouped report: `Docs/researches/groups/group-004709-a20ba873e667_research.md`

## `sources/elfutils/libdw/cfi.c`
- Purpose: executes DWARF Call Frame Information programs and materializes a `Dwarf_Frame` state for a target PC.
- Important symbols: `duplicate_frame_state`, `enough_registers`, `require_cfa_offset`, `execute_cfi`, `cie_cache_initial_state`, `__libdw_frame_at_address`; macro helpers `cfi_assert` and `register_rule`.
- Dependencies: `dwarf.h` CFI opcodes, backend ABI defaults via `ebl_openbackend`/`ebl_abi_cfi`, `encoded-value.h` for `DW_CFA_set_loc`, memory-access/LEB readers, `cfi.h` frame/CIE/FDE structures.
- Integration role: core unwinding interpreter for `.debug_frame`/`.eh_frame`; caches CIE-derived initial state, overlays backend ABI rules, then runs FDE instructions to compute register/CFA recovery rules.
- Risks: complex bounds/state machine code; dynamic register table growth must remain overflow-safe; ABI-specific hacks (`default_same_value`, SPARC `GNU_window_save`, AArch64 `ra_sign_state`) encode cross-architecture policy in one interpreter.
- Study notes: only LOC-advancing opcodes exit the switch to update row intervals; expression rules store section offsets rather than parsed ops, deferring parsing to consumers like `dwarf_frame_cfa`.
