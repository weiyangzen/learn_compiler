# Research: sources/bpf-next/arch/powerpc/sysdev/ge/ge_pic.h

Source group: `group-000853-d2817b39254f`
Grouped report: `Docs/researches/groups/group-000853-d2817b39254f_research.md`

## `sources/bpf-next/arch/powerpc/sysdev/ge/ge_pic.h`
- Purpose: minimal GE PIC interface header.
- Key symbols/config: `gef_pic_get_irq()` and `gef_pic_init(struct device_node *)`.
- Dependencies/integration/risks: tiny surface; callers must provide DT node and parent cascade setup context.
