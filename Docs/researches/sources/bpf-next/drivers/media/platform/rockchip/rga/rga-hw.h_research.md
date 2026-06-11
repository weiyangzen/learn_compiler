# Research: sources/bpf-next/drivers/media/platform/rockchip/rga/rga-hw.h

Source group: `group-002205-5f6a8d1c40e7`
Grouped report: `Docs/researches/groups/group-002205-5f6a8d1c40e7_research.md`

## `sources/bpf-next/drivers/media/platform/rockchip/rga/rga-hw.h`
RGA hardware ABI header: register addresses, format IDs, mode constants, and union layouts for command-buffer fields. It is essential binary-tooling context for `rga-hw.c`; study `RGA_CMDBUF_SIZE` carefully because it is defined as `0x20` but used like a 32-word register window elsewhere, making unit interpretation a likely bug source.
