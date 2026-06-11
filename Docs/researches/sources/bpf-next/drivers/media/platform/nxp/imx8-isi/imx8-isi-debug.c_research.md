# Research: sources/bpf-next/drivers/media/platform/nxp/imx8-isi/imx8-isi-debug.c

Source group: `group-002193-b775997225d0`
Grouped report: `Docs/researches/groups/group-002193-b775997225d0_research.md`

## `sources/bpf-next/drivers/media/platform/nxp/imx8-isi/imx8-isi-debug.c`

- Purpose: debugfs register dump support for each ISI pipe.
- Important symbols: `mxc_isi_debug_dump_regs_show()` emits a curated register list, with extra extended-address registers when `has_36bit_dma` is true; `mxc_isi_debug_init()` creates one debugfs file per pipe under a device-named root.
- Dependencies: debugfs, seq_file helpers, runtime PM, direct MMIO register access, and register constants from `imx8-isi-regs.h`.
- Integration role: provides low-level observability for channel state without affecting core data path logic.
- Risks: only dumps per-pipe registers and only when runtime PM reports the device is in use; there is no synchronization beyond PM gating, so dumps are observational rather than transactionally consistent.
- Study notes: the register list is a useful guide to what the hardware programming surface looks like in practice, especially buffer-address, crop, scale, CSC, and flow-control registers.
