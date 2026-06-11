# Research: sources/bpf-next/arch/mips/dec/reset.c

Source group: `group-000771-bb92952b13b2`
Grouped report: `Docs/researches/groups/group-000771-bb92952b13b2_research.md`

## `sources/bpf-next/arch/mips/dec/reset.c`
Purpose: restart/halt/poweroff hooks for DECstations by jumping back to PROM. Key symbols: `back_to_prom()`, `dec_machine_restart()`, `dec_machine_halt()`, `dec_machine_power_off()`, `dec_intr_halt()`. Dependencies/integration: uses fixed PROM entry `CKSEG1ADDR(0x1fc00000)` and is installed by DEC platform setup. Risks/study: `power_off` is just halt-to-PROM because hardware lacks a software power switch.
