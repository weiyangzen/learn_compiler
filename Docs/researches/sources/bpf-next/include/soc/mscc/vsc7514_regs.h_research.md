# Research: sources/bpf-next/include/soc/mscc/vsc7514_regs.h

Source group: `group-003847-81d80cbe9517`
Grouped report: `Docs/researches/groups/group-003847-81d80cbe9517_research.md`

## `sources/bpf-next/include/soc/mscc/vsc7514_regs.h`
- Purpose: SoC-specific extern declarations for the VSC7514 Ocelot register description tables.
- Important symbols: `vsc7514_vcap_props[]`, `vsc7514_regfields[REGFIELD_MAX]`, and `vsc7514_regmap[TARGET_MAX]`.
- Dependencies: explicit include of `<soc/mscc/ocelot_vcap.h>`; also depends on declarations of `struct reg_field`, `REGFIELD_MAX`, `TARGET_MAX`, and target enums from broader Ocelot headers.
- Integration role: ties generic Ocelot driver logic to the concrete VSC7514 register layout and VCAP geometry.
- Risks: extern-only contract; any mismatch between declaration sizes and definition tables elsewhere will surface only at compile/link/runtime usage.
- Study notes: this is the entry point for SoC binding, not logic. Follow these symbols to the implementation tables when mapping block indices to real addresses.
