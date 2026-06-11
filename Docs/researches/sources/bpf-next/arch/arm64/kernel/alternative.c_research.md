# Research: sources/bpf-next/arch/arm64/kernel/alternative.c

Source group: `group-000730-1c1cc0b1c6aa`
Grouped report: `Docs/researches/groups/group-000730-1c1cc0b1c6aa_research.md`

## `sources/bpf-next/arch/arm64/kernel/alternative.c`
Purpose: runtime patching of alternative instruction sequences in kernel text, modules, and the vDSO.

Important symbols/configuration: `alt_instr` pointer helpers, `alternative_is_applied()`, `get_alt_insn()`, `patch_alternative()`, private `clean_dcache_range_nopatch()`, `__apply_alternatives()`, vDSO scanning via ELF sections, `apply_boot_alternatives()`, `apply_alternatives_all()`, `apply_alternatives_module()`, and exported `alt_cb_patch_nops()`.

Dependencies/integration: depends on cpufeature capability bitmaps, instruction decoder/rewriter helpers, stop_machine, cache maintenance, lm aliases, and `vdso_start`.

Risks/study notes: PC-relative instructions are rewritten carefully for new placement; literal-using instructions other than handled branch/adrp cases trigger `BUG()`. Early/noinstr constraints explain why cache maintenance is reimplemented locally and why stop-machine synchronization is extremely simple.
