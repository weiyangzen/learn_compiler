# Research: sources/bpf-next/drivers/media/platform/verisilicon/Makefile

Source group: `group-002223-6165a0a38da3`
Grouped report: `Docs/researches/groups/group-002223-6165a0a38da3_research.md`

## `sources/bpf-next/drivers/media/platform/verisilicon/Makefile`
- Purpose: build composition for `hantro-vpu.o`, listing core codec/common objects and appending SoC-specific backends under Kconfig guards.
- Important symbols/configuration: unconditional core objects include driver glue, V4L2 layer, postproc, G1/G2 codec blocks, and codec helpers; `hantro-vpu-$(CONFIG_VIDEO_HANTRO_*)` appends backend objects per platform.
- Dependencies/integration: directly mirrors the Kconfig symbols from the same directory; the final module name is `hantro-vpu`.
- Risks/study notes: object ordering is explicit and relevant for link composition; adding new codec/platform support requires coordinated Kconfig and Makefile changes to avoid silently unbuilt sources.
