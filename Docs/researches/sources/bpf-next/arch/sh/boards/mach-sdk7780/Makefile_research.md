# Research: sources/bpf-next/arch/sh/boards/mach-sdk7780/Makefile

Source group: `group-000876-e515f0317eaa`
Grouped report: `Docs/researches/groups/group-000876-e515f0317eaa_research.md`

## `sources/bpf-next/arch/sh/boards/mach-sdk7780/Makefile`
Purpose: build rules for SDK7780. Important configuration: always links `setup.o` and `irq.o`. Integration role: simple split between machine/device init and FPGA IRQ controller. Risks/study: no optional objects here.
