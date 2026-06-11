# Research: sources/bpf-next/sound/arm/pxa2xx-ac97-regs.h

Source group: `group-004206-2449397c041b`
Grouped report: `Docs/researches/groups/group-004206-2449397c041b_research.md`

## `sources/bpf-next/sound/arm/pxa2xx-ac97-regs.h`
- Purpose: register map for the PXA AC97 controller.
- Important symbols/config: defines control/status registers (`GCR`, `GSR`, FIFO registers, codec windows), interrupt/status bits, and codec-space base offsets (`PAC_REG_BASE`, `SAC_REG_BASE`, `PMC_REG_BASE`, `SMC_REG_BASE`).
- Dependencies/integration: consumed by `pxa2xx-ac97-lib.c` to program resets, poll completion, clear modem interrupt side effects, and choose codec address windows.
- Risks/study notes: some fields are SoC-conditional, notably `GCR_CLKBPB` under `CONFIG_PXA3xx`, so readers need to pair this header with the CPU-specific branches in the C file.
