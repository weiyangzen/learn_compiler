# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/tonga_sdma_pkt_open.h

Source group: `group-001361-7c813125bbe8`
Grouped report: `Docs/researches/groups/group-001361-7c813125bbe8_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/tonga_sdma_pkt_open.h`
Purpose: macro-only SDMA packet layout definition for Tonga-era AMD GPU DMA engines. It encodes opcodes, sub-opcodes, field masks/shifts, and per-packet dword layouts for command stream construction.

Important symbols/configuration: top-level `SDMA_OP_*` and `SDMA_SUBOP_*` select packet classes; each packet family then exposes `*_OFFSET`, `*_MASK`, `*_SHIFT`, and packing helpers like `SDMA_PKT_COPY_LINEAR_HEADER_OP(x)`. Covered packet types include linear/tiled copy, broadcast copy, subwindow copy, write, indirect, semaphore, fence, poll, atomic, timestamp, trap, nop, and more.

Dependencies/integration: standalone header, but intended to be consumed by SDMA ring/IB emit code elsewhere in amdgpu. The macros are ABI-critical because they describe firmware/hardware command encoding rather than internal software structures.

Risks: no type checking, lots of repeated patterns, and correctness depends entirely on callers using the right packet form and field width. Any wrong mask/shift or address-width misuse becomes malformed GPU command streams. The header also mixes many similar packet variants, so copy/paste mistakes are easy.

Study notes: treat this as a packet ISA map. Start from opcode/sub-opcode groupings, then read each packet in dword order using the `*_offset` values. The recurring “header/count/address/parameter” structure makes it easier to compare linear, tiled, and broadcast variants.
