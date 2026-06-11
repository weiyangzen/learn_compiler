# Research: sources/bpf-next/arch/mips/include/asm/xtalk/xwidget.h

Source group: `group-000785-4bbae454bc98`
Grouped report: `Docs/researches/groups/group-000785-4bbae454bc98_research.md`

## `sources/bpf-next/arch/mips/include/asm/xtalk/xwidget.h`
- Xtalk widget register map, identification constants, known-widget table, and typed register/ID layouts.
- Important symbols: widget config register offsets, bit masks, manufacturer/part IDs, `struct widget_ident`, `widget_idents[]`, `widget_cfg_t`, `w_err_cmd_word_u`, and `XWIDGET_HARDWARE_ID_MATCH`.
- Risks/study notes: register access is specified as 32-bit only; the built-in identification table is `__initconst`, so it is intended for discovery/bring-up rather than long-lived runtime mutation.
