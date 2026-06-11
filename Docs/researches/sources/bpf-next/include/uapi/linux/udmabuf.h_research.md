# Research: sources/bpf-next/include/uapi/linux/udmabuf.h

Source group: `group-003882-36b6e683c50c`
Grouped report: `Docs/researches/groups/group-003882-36b6e683c50c_research.md`

## `sources/bpf-next/include/uapi/linux/udmabuf.h`
Userspace ABI for creating dma-bufs from memfd-backed ranges. `struct udmabuf_create`, `udmabuf_create_item`, `udmabuf_create_list`, `UDMABUF_FLAGS_CLOEXEC`, and the `UDMABUF_CREATE*` ioctls are the central pieces. Dependencies are `<linux/types.h>` and `<linux/ioctl.h>`; integration is with graphics/accelerator stacks wanting sharable DMA memory from userspace-managed file-backed regions. Risk lies in flexible-array handling, count/size validation, and alignment/range correctness for backing memfd segments.
