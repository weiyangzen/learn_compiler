# Research: sources/bpf-next/drivers/media/platform/rockchip/rga/rga.c

Source group: `group-002205-5f6a8d1c40e7`
Grouped report: `Docs/researches/groups/group-002205-5f6a8d1c40e7_research.md`

## `sources/bpf-next/drivers/media/platform/rockchip/rga/rga.c`
Main Rockchip RGA mem2mem driver: it defines supported formats, per-file context creation, ioctl handlers for format/crop/control, mem2mem scheduling, ISR completion, DT/clock/reset/PM handling, command-buffer allocation, and video-device registration. The most important visible risk is cross-file: `dma_alloc_attrs()` allocates only `RGA_CMDBUF_SIZE` bytes while `rga-hw.c` writes/clears `RGA_CMDBUF_SIZE * 4` bytes and syncs `PAGE_SIZE`, which strongly suggests a command-buffer size mismatch/overflow bug.
