# Research: sources/bpf-next/drivers/remoteproc/da8xx_remoteproc.c

Source group: `group-003134-906e63c46c7f`
Grouped report: `Docs/researches/groups/group-003134-906e63c46c7f_research.md`

## `sources/bpf-next/drivers/remoteproc/da8xx_remoteproc.c`
- Purpose: TI DA8xx/OMAP-L138 remoteproc implementation for the DSP core, including boot/reset/clock control, fixed internal memories, reserved-memory hookup, and CHIPSIG-based virtqueue interrupts.
- Key symbols/config: `struct da8xx_rproc` stores `rproc`, three internal memory mappings, DSP clock/reset, IRQ metadata, and MMIO pointers for `chipsig` and `host1cfg`; `da8xx_rproc_ops` implements `.start`, `.stop`, and `.kick`; `da8xx_rproc_callback()` detects `SYSCFG_CHIPSIG0`, clears it, manually ACKs the IRQ chip, and wakes the threaded handler that services both vrings.
- Integration, risks, study notes: probe depends on a DSP clock, exclusive reset, DT reserved memory, three named memory რეს (`l2sram`, `l1pram`, `l1dram`), one IRQ, and MMIO resources named `chipsig` and `host1cfg`; recovery is explicitly disabled, boot addresses must be 1KB-aligned, and kicks always raise `SYSCFG_CHIPSIG2` regardless of `vqid`, so the design assumes very simple mailbox semantics.
