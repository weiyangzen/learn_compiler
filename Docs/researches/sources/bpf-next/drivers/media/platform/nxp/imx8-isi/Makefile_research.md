# Research: sources/bpf-next/drivers/media/platform/nxp/imx8-isi/Makefile

Source group: `group-002193-b775997225d0`
Grouped report: `Docs/researches/groups/group-002193-b775997225d0_research.md`

## `sources/bpf-next/drivers/media/platform/nxp/imx8-isi/Makefile`

- Purpose: build composition for the ISI driver objects.
- Important symbols/configuration: base objects are `imx8-isi-core.o`, `crossbar.o`, `gasket.o`, `hw.o`, `pipe.o`, and `video.o`; `imx8-isi-debug.o` is gated by `CONFIG_DEBUG_FS`; `imx8-isi-m2m.o` is gated by `CONFIG_VIDEO_IMX8_ISI_M2M`.
- Dependencies: tied directly to the Kconfig symbols in the same directory.
- Integration role: shows the architectural split of the driver into top-level orchestration, routing, hardware programming, video node handling, optional debugfs, and optional mem2mem.
- Risks: none in logic, but it is the authoritative view of which subsystems exist in this repository subset.
- Study notes: missing object names in this subset (`pipe`, `video`, `m2m`) explain why several prototypes in `imx8-isi-core.h` are unresolved here by design.
