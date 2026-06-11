# Research: sources/elfutils/tests/addrcfi.c

Source group: `group-004721-93a6a0a63e21`
Grouped report: `Docs/researches/groups/group-004721-93a6a0a63e21_research.md`

## `sources/elfutils/tests/addrcfi.c`
- Purpose: CLI test tool for CFI lookup at given PCs, printing `.eh_frame` and `.debug_frame` interpretations plus per-register unwind rules.
- Important symbols: `handle_cfi` calls `dwarf_cfi_addrframe`, `dwarf_frame_info`, `dwarf_frame_cfa`; `print_register` uses `dwarf_frame_register`; `op_name` maps DWARF ops via `known-dwarf.h`.
- Dependencies: `dwfl_standard_argp`, `dwfl_module_eh_cfi`, `dwfl_module_dwarf_cfi`, `dwfl_module_register_names`, `libdw` frame APIs.
- Integration role: validates unwind-expression decoding and backend register naming, useful when changing CFI parsing or architecture register metadata.
- Risks: output is diagnostic-text oriented, so tests consuming it are sensitive to formatting; assumes modules/addresses resolve cleanly and frees `Dwarf_Frame *` returned through these APIs.
- Study notes: compare `.eh_frame` vs `.debug_frame` behavior; `bias` handling matters because addresses are reported in process/module coordinates while libdw frame APIs use unbiased PCs.
