# Research: sources/bpf-next/drivers/media/platform/rockchip/rga/rga-hw.c

Source group: `group-002205-5f6a8d1c40e7`
Grouped report: `Docs/researches/groups/group-002205-5f6a8d1c40e7_research.md`

## `sources/bpf-next/drivers/media/platform/rockchip/rga/rga-hw.c`
Programs the RGA command buffer and starts jobs: it computes scaling factors, derives source/destination address offsets for crop/rotation/mirroring, writes MMU base addresses, selects CSC/format/stride/active-size fields, and kicks the engine. Integration is via `rga_ctx` and the command buffer allocated in `rga.c`; key risks are the heavy reliance on bitfield unions for hardware layout, special-case version quirks in scaling setup, and a strong size-unit ambiguity around `RGA_CMDBUF_SIZE` because this file treats it as a count of `u32` registers.
