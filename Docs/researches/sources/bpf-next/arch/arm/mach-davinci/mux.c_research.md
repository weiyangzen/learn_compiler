# Research: sources/bpf-next/arch/arm/mach-davinci/mux.c

Source group: `group-000697-9f2083da78ed`
Grouped report: `Docs/researches/groups/group-000697-9f2083da78ed_research.md`

## `sources/bpf-next/arch/arm/mach-davinci/mux.c`
- Purpose and role: runtime pinmux programming helper for legacy DaVinci boards.
- Key symbols/config: `davinci_cfg_reg()`, lazy `ioremap()` of `pinmux_base`, `mux_spin_lock`, optional warnings/debug logging.
- Dependencies, risks, study notes: depends on `davinci_soc_info.pinmux_*` tables populated by SoC init. It updates registers with raw MMIO and no refcounting/unmap; acceptable for permanent pinmux state.
