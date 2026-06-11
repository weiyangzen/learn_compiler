# Research: sources/bpf-next/drivers/media/platform/rockchip/rkvdec/Kconfig

Source group: `group-002207-ae549b6e212a`
Grouped report: `Docs/researches/groups/group-002207-ae549b6e212a_research.md`

## `sources/bpf-next/drivers/media/platform/rockchip/rkvdec/Kconfig`
Purpose: Kconfig entry for the Rockchip video decoder driver.

Important configuration:
- `config VIDEO_ROCKCHIP_VDEC` is `tristate`, gated by `ARCH_ROCKCHIP || COMPILE_TEST` and `VIDEO_DEV`.
- It selects core media dependencies needed by a mem2mem decoder stack: `MEDIA_CONTROLLER`, `VIDEOBUF2_DMA_CONTIG`, `VIDEOBUF2_VMALLOC`, `V4L2_MEM2MEM_DEV`, `V4L2_H264`, and `V4L2_VP9`.
- Help text states the module name is `rockchip-vdec`.

Integration role:
- This is the build-time feature switch that pulls in the whole `rkvdec` directory.
- Codec selections visible here indicate H.264 and VP9 userspace API exposure; HEVC support may exist in sources but is not separately selected in this file.

Risks:
- Build availability is architecture-gated; non-Rockchip testing relies on `COMPILE_TEST`.
- Selected symbols imply both contiguous DMA and vmalloc helpers are required by the implementation.

Study notes:
- This file defines only enablement and dependency shape, not runtime behavior.
