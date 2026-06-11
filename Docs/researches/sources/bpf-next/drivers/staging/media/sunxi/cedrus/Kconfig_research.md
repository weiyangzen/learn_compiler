# Research: sources/bpf-next/drivers/staging/media/sunxi/cedrus/Kconfig

Source group: `group-003340-05c19c960dd2`
Grouped report: `Docs/researches/groups/group-003340-05c19c960dd2_research.md`

## `sources/bpf-next/drivers/staging/media/sunxi/cedrus/Kconfig`
Declares `VIDEO_SUNXI_CEDRUS` as a tristate stateless VPU decoder with V4L2 mem2mem, DMA-contig, media controller, SRAM, OF, reset, and DMA dependencies. This config materially defines the subsystem contract: a request-based V4L2 decoder, not a stateful codec API. Study note: selected features explain many code choices later, especially requests and media-controller setup.
