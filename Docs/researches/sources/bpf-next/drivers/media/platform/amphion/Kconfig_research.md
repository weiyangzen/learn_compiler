# Research: sources/bpf-next/drivers/media/platform/amphion/Kconfig

Source group: `group-002179-dc943e173624`
Grouped report: `Docs/researches/groups/group-002179-dc943e173624_research.md`

## `sources/bpf-next/drivers/media/platform/amphion/Kconfig`
- Purpose: Build-time option for the NXP Amphion VPU codec driver family.
- Important symbols/config: `CONFIG_VIDEO_AMPHION_VPU` is tristate, depends on mem2mem/media/video/mailbox support and `ARCH_MXC || COMPILE_TEST`, and selects media-controller, m2m, DMA-contig, and vmalloc helpers.
- Dependencies/integration: Enables a larger multi-file codec driver stack for encode/decode on i.MX8Q-class hardware.
- Risks/study notes: Only the top-level option is visible here; per-codec granularity is not exposed in this snippet.
