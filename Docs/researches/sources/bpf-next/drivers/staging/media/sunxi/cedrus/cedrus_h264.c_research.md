# Research: sources/bpf-next/drivers/staging/media/sunxi/cedrus/cedrus_h264.c

Source group: `group-003340-05c19c960dd2`
Grouped report: `Docs/researches/groups/group-003340-05c19c960dd2_research.md`

## `sources/bpf-next/drivers/staging/media/sunxi/cedrus/cedrus_h264.c`
Programs the H.264 engine: SRAM tables, DPB/framebuffer list, ref lists, scaling matrices, pred-weight tables, slice/header registers, side-buffer allocation, IRQ handling, and trigger/start-stop hooks. Important details are `CEDRUS_H264_FRAME_NUM`, dynamic MV-col buffer sizing per capture buffer, large-frame extra DRAM buffers, and explicit bit flushing instead of `VLD_OFFSET` due to observed corruption. Risks are abundant hardware quirks captured by `FIXME`s, dependence on userspace-provided stateless controls being internally coherent, and side-buffer lifetime coupled to capture queue contents.
