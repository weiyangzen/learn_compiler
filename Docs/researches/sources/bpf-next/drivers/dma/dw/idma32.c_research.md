# Research: sources/bpf-next/drivers/dma/dw/idma32.c

Source group: `group-001261-6ffe31441b8f`
Grouped report: `Docs/researches/groups/group-001261-6ffe31441b8f_research.md`

## `sources/bpf-next/drivers/dma/dw/idma32.c`
- Alternate controller-ops backend for Intel iDMA32/xbar variants, overriding initialization, suspend/resume, bytes/block math, maxburst encoding, device naming, and FIFO partition programming.
- Important symbols are xbar/MMIO helper offsets, `idma32_initialize_chan_xbar()` vs `_generic()`, `idma32_fifo_partition()`, and `idma32_dma_probe/remove()`.
- Dependencies: same generic `core.c` engine, plus `internal.h` quirk/platform data and PCI device topology when crossbar mode is used (`chan.slave` may need to be a PCI device).
- Integration role: plugs into the same generic runtime but adapts semantics where iDMA32 treats block size as raw bytes and has extra sideband configuration registers.
- Risks/study notes: this backend changes transfer-size arithmetic and channel initialization materially; reusing generic DW assumptions here would be incorrect, especially around FIFO draining and XBAR device-function routing.
