# Research: sources/bpf-next/drivers/clk/ingenic/pm.c

Source group: `group-001106-5e0fd25eddf2`
Grouped report: `Docs/researches/groups/group-001106-5e0fd25eddf2_research.md`

## `sources/bpf-next/drivers/clk/ingenic/pm.c`
- Shared Ingenic PM syscore hook; stores a single `ingenic_cgu_base` and toggles `LCR_LOW_POWER_MODE` in `CGU_REG_LCR` on suspend/resume.
- Integration is minimal but cross-cutting, because every SoC init file calls `ingenic_cgu_register_syscore()`; the main risk is the singleton global base, so multiple CGU instances would race/overwrite each other, and only one low-power bit is managed here.
