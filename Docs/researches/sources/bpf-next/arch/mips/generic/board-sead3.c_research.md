# Research: sources/bpf-next/arch/mips/generic/board-sead3.c

Source group: `group-000771-bb92952b13b2`
Grouped report: `Docs/researches/groups/group-000771-bb92952b13b2_research.md`

## `sources/bpf-next/arch/mips/generic/board-sead3.c`
Purpose: legacy-board support for SEAD-3 with YAMON-based FDT fixups and counter calibration. Key symbols: `sead3_detect()`, `append_memory()`, `remove_gic()`, `sead3_fdt_fixups[]`, `sead3_fixup_fdt()`, `sead3_measure_hpt_freq()`, `MIPS_MACHINE(sead3)`. Dependencies/integration: detects board by revision register, appends memory/bootargs/serial info via `yamon-dt`, optionally removes the GIC DT node and rewires device interrupts to CPU interrupt controller, and measures HPT from a sampled status bit. Risks/study: FDT surgery is extensive and failure-prone; memory defaults to a static 384MB region map.
