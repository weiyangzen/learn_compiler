# Research: sources/bpf-next/drivers/video/fbdev/c2p.h

Source group: `group-003481-6126cdebb91e`
Grouped report: `Docs/researches/groups/group-003481-6126cdebb91e_research.md`

## `sources/bpf-next/drivers/video/fbdev/c2p.h`
- Small export header for chunky-to-planar conversion helpers used by planar framebuffer code.
- Declares `c2p_planar()` for one-plane-per-word layouts and `c2p_iplan2()` for 2-byte interleaved planar layouts; both operate on 8-bit chunky source pixels and are implemented in companion `.c` files.
- Study note: this is a pure interface header; validation of `bpp`, alignment, and endianness assumptions is deferred to the implementations.
