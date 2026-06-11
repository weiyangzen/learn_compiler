# Research: sources/bpf-next/drivers/staging/media/meson/vdec/Kconfig

Source group: `group-003339-9e3bfd5802fe`
Grouped report: `Docs/researches/groups/group-003339-9e3bfd5802fe_research.md`

## `sources/bpf-next/drivers/staging/media/meson/vdec/Kconfig`
- Purpose: build toggle for the Amlogic Meson mem2mem video decoder.
- Important config: `CONFIG_VIDEO_MESON_VDEC` depends on `VIDEO_DEV && HAS_DMA`, `ARCH_MESON || COMPILE_TEST`, and selects `VIDEOBUF2_DMA_CONTIG`, `V4L2_MEM2MEM_DEV`, `MESON_CANVAS`.
- Integration role: enables the `meson-vdec` platform driver stack.
- Study notes: capability scope in help text is GXBB/GXL/GXM; later code also handles G12A/SM1 via DT match.
