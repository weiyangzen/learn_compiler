# Research: sources/bpf-next/arch/alpha/kernel/pc873xx.c

Source group: `group-000678-a82547cd5dbd`
Grouped report: `Docs/researches/groups/group-000678-a82547cd5dbd_research.md`

## `sources/bpf-next/arch/alpha/kernel/pc873xx.c`
Purpose: probe and minimally configure National Semiconductor PC873xx Super I/O chips.
Important symbols: `pc873xx_probe`, `pc873xx_get_base`, `pc873xx_get_model`, `pc873xx_enable_epp19`, `pc873xx_enable_ide`; static probe list and model table.
Dependencies/integration: uses I/O port access plus register definitions from `pc873xx.h`; reserves probe I/O regions with `request_region`.
Risks/study notes: model detection is simple SID-pattern matching; `pc873xx_write` disables local IRQs and double-writes data because hardware requires it.
