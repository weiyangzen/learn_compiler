# Research: sources/bpf-next/drivers/dma/dw/core.c

Source group: `group-001261-6ffe31441b8f`
Grouped report: `Docs/researches/groups/group-001261-6ffe31441b8f_research.md`

## `sources/bpf-next/drivers/dma/dw/core.c`
- Main generic runtime for Synopsys DesignWare AHB DMAC: descriptor pool management, software and hardware LLP submission, IRQ/tasklet completion path, slave and memcpy descriptor preparation, residue reporting, pause/resume/terminate, and device registration.
- Important symbols include `struct dw_desc` lifecycle helpers, `dwc_dostart()` for hard/soft LLP start, `dwc_scan_descriptors()` for residue/completion tracking, `dw_dma_interrupt()` + tasklet, `dwc_prep_dma_memcpy()`, `dwc_prep_slave_sg()`, and `do_dma_probe()/remove()`.
- Dependencies: `internal.h`, controller-specific ops filled by `dw.c` or `idma32.c`, dmaengine core, consistent descriptor DMA pool, and MMIO register helpers from private headers not shown here.
- Integration role: this is the shared engine implementation used by both platform and PCI front-ends, with controller-specific behavior injected via function pointers on `struct dw_dma`.
- Risks/study notes: soft LLP emulation is subtle and depends on interrupts to advance blocks; descriptor residue logic mixes IRQ status, LLP pointer matching, and per-block byte conversion, so bugs here would show up as wrong completions or stuck channels rather than obvious build failures.
