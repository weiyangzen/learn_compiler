# Research: sources/bpf-next/arch/m68k/mac/psc.c

Source group: `group-000763-70319ecea3ef`
Grouped report: `Docs/researches/groups/group-000763-70319ecea3ef_research.md`

## `sources/bpf-next/arch/m68k/mac/psc.c`
Handles the AV-machine PSC controller used for SCC/MACE/DSP-related interrupts and DMA control. `psc_init()` detects only `MAC_MODEL_C660`/`MAC_MODEL_Q840`, kills DMA channels, optionally dumps debug state, and masks/clears interrupt groups; `psc_irq()` dispatches four sub-bits per autovector level, and enable/disable manipulate PSC IER bytes. Main study notes are the MMIO byte/word access pattern and the hard-coded 0x30/0x40/0x50/0x60 group layout.
