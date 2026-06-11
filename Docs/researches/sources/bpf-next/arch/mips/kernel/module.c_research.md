# Research: sources/bpf-next/arch/mips/kernel/module.c

Source group: `group-000787-97323aa76301`
Grouped report: `Docs/researches/groups/group-000787-97323aa76301_research.md`

## `sources/bpf-next/arch/mips/kernel/module.c`
Purpose: MIPS module relocation backend plus module DBE exception-table registration and jump-label finalization.

Key symbols/configuration: relocation helpers for `R_MIPS_*` types, HI16/LO16 chain tracking via `struct mips_hi16`, core driver `__apply_relocate()`, exported `apply_relocate()`/`apply_relocate_add()`, DBE table search `search_module_dbetables()`, `module_finalize()`, and `module_arch_cleanup()`.

Dependencies/integration: operates on ELF module sections/symbols, handles REL vs RELA style, uses `jump_label_apply_nops()` when enabled, and maintains a global `dbe_list` protected by `dbe_lock`.

Risks/study notes: HI16/LO16 pairing is stateful; malformed reloc streams or mismatched values are treated as dangerous. PC-relative and J-format relocations perform explicit overflow/range checks, which are critical for module safety on MIPS.
