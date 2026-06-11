# Research: sources/bpf-next/arch/mips/pic32/pic32mzda/time.c

Source group: `group-000796-817565307148`
Grouped report: `Docs/researches/groups/group-000796-817565307148_research.md`

## `sources/bpf-next/arch/mips/pic32/pic32mzda/time.c`
Purpose: PIC32MZDA timer/clocksource setup and core-timer IRQ mapping. Key symbols: `pic32_xlate_core_timer_irq()`, `get_c0_compare_int()`, and `plat_time_init()`. Dependencies: OF node match for `"microchip,pic32mzda-infra"`, OF clock init, early PB clock helper, and generic MIPS `timer_probe()`. Integration role: maps the core timer interrupt from DT when possible, sets `mips_hpt_frequency`, and starts timer infrastructure. Risks/study notes: falls back to legacy interrupt 0 mapping if DT lookup fails.
