# Research: sources/bpf-next/include/uapi/linux/ivtvfb.h

Source group: `group-003873-c35de0fbba2e`
Grouped report: `Docs/researches/groups/group-003873-c35de0fbba2e_research.md`

## `sources/bpf-next/include/uapi/linux/ivtvfb.h`
Purpose: private framebuffer DMA ioctl ABI for ivtv OSD framebuffer. Important symbols: `struct ivtvfb_dma_frame` and `IVTVFB_IOC_DMA_FRAME`. Dependencies/integration: depends on compiler annotations and basic types; likely complements ivtv media device control with OSD DMA uploads. Risks/study notes: header assumes `BASE_VIDIOC_PRIVATE` is visible elsewhere, so include ordering matters for standalone userspace builds.
