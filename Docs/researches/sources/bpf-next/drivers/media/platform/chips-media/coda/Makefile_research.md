# Research: sources/bpf-next/drivers/media/platform/chips-media/coda/Makefile

Source group: `group-002182-97a4394f1639`
Grouped report: `Docs/researches/groups/group-002182-97a4394f1639_research.md`

## `sources/bpf-next/drivers/media/platform/chips-media/coda/Makefile`
- Aggregates the Coda VPU module from `coda-common.o`, `coda-bit.o`, `coda-gdi.o`, `coda-h264.o`, `coda-mpeg2.o`, `coda-mpeg4.o`, and `coda-jpeg.o`, linked as `coda-vpu.o`.
- Also builds `imx-vdoa.o` when `CONFIG_VIDEO_IMX_VDOA` is enabled.
- Integration role: shows the codec is split by common infrastructure plus per-codec helpers, and that VDOA is a separate object gated by a secondary config symbol.
