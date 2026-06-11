# Research: sources/bpf-next/drivers/gpu/host1x/hw/debug_hw_1x01.c

Source group: `group-001847-a78e5601f599`
Grouped report: `Docs/researches/groups/group-001847-a78e5601f599_research.md`

## `sources/bpf-next/drivers/gpu/host1x/hw/debug_hw_1x01.c`
Implements debug register dumps for older host1x generations: active/waiting channel state, DMA pointers, command FIFO peeking, and MLOCK ownership reporting via sync registers. Dependencies are 1x01-style channel/sync register macros. Integration role: backend for `host1x_debug_ops` when `HOST1X_HW < 6`. Risk/study note: FIFO peek logic manually walks circular buffers and is sensitive to register layout macros.
