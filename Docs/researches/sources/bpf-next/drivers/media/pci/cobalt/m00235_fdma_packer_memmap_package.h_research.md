# Research: sources/bpf-next/drivers/media/pci/cobalt/m00235_fdma_packer_memmap_package.h

Source group: `group-002157-1635e6eb0bde`
Grouped report: `Docs/researches/groups/group-002157-1635e6eb0bde_research.md`

## `sources/bpf-next/drivers/media/pci/cobalt/m00235_fdma_packer_memmap_package.h`
- Purpose: generated register ABI for the FDMA packer block.
- Important symbols: one-register `struct m00235_fdma_packer_regmap`; enable, pack-format, and endianness masks.
- Dependencies: programmed by `cobalt_enable_input()`.
- Integration role: selects how incoming pixel buses are packed into DMA memory (`YUYV`, `RGB24`, `BGR32` path variants).
- Study notes: the driver maps V4L2 pixel formats directly onto `PACK_FORMAT` values here.
