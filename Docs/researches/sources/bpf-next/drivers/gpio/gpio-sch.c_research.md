# Research: sources/bpf-next/drivers/gpio/gpio-sch.c

Source group: `group-001313-3b06f0254741`
Grouped report: `Docs/researches/groups/group-001313-3b06f0254741_research.md`

## `sources/bpf-next/drivers/gpio/gpio-sch.c`
- Purpose: Intel SCH/Poulsbo GPIO controller with split core/resume banks and optional ACPI GPE-based interrupt dispatch.
- Important symbols/config: register groups `GEN/GIO/GLV/...`, bank split via `resume_base`, `sch_gpio_offset()/bit()`, IRQ chip `sch_irqchip`, ACPI GPE number `GPE0E_GPIO`.
- Dependencies/integration: platform device IDs select GPIO counts and bank layout; IRQ delivery is optional and installed through ACPICA GPE handlers instead of a normal parent interrupt line.
- Risks: direction-output cannot preset the value before switching direction, so the code documents a possible short low pulse on external pull-ups; if GPE setup fails, GPIO still works but without IRQ support.
- Study notes: `GGPE` masks GPIO interrupt generation, `GTPE/GTNE` choose rising/falling edges, and pending bits are read from both core and resume-bank `GTS` registers then combined into one bitmap.
