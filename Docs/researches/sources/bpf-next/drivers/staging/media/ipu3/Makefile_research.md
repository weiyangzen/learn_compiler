# Research: sources/bpf-next/drivers/staging/media/ipu3/Makefile

Source group: `group-003334-0dc19af80255`
Grouped report: `Docs/researches/groups/group-003334-0dc19af80255_research.md`

## `sources/bpf-next/drivers/staging/media/ipu3/Makefile`
- Purpose: object list and final module assembly for the IPU3 ImgU staging driver.
- Important symbols/config: `ipu3-imgu-objs` aggregates `ipu3-mmu.o`, DMA mapping, firmware/CSS support, params, V4L2 glue, and top-level `ipu3.o`; `obj-$(CONFIG_VIDEO_IPU3_IMGU)` emits the `ipu3-imgu` module when enabled.
- Integration role: shows that the IPU3 driver is linked as one composite module with CSS, MMU, and V4L2 layers built together.
- Study notes/risk: useful as a component inventory only; implementation and ABI details for those object files are outside the provided subset.
