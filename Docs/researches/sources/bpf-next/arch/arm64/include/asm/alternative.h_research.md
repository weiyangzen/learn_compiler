# Research: sources/bpf-next/arch/arm64/include/asm/alternative.h

Source group: `group-000726-90fa31c69e2e`
Grouped report: `Docs/researches/groups/group-000726-90fa31c69e2e_research.md`

## `sources/bpf-next/arch/arm64/include/asm/alternative.h`
- Purpose: Public arm64 alternatives API for C code and assembly consumers.
- Important symbols: `struct alt_instr`, `alternative_cb_t`, `apply_boot_alternatives`, `apply_alternatives_all`, `alternative_is_applied`, module patch helpers, `alt_cb_patch_nops`. Study note: this header is intentionally thin; most mechanics live in `alternative-macros.h` and runtime patching code elsewhere.
