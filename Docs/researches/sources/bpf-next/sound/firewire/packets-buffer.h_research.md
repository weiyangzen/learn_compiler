# Research: sources/bpf-next/sound/firewire/packets-buffer.h

Source group: `group-004217-80e9bb9ff7fd`
Grouped report: `Docs/researches/groups/group-004217-80e9bb9ff7fd_research.md`

## `sources/bpf-next/sound/firewire/packets-buffer.h`
- Purpose: Declares the packet-buffer helper abstraction.
- Important symbols: `struct iso_packets_buffer` wraps `fw_iso_buffer` plus an array of `{buffer, offset}` packet descriptors; init/destroy prototypes.
- Dependencies: DMA mapping and FireWire core headers.
- Integration role: Public internal header consumed by FireWire sound transport code.
- Risks: No capacity field in the struct; callers must track packet count themselves.
- Study notes: Offsets are stored separately from virtual pointers, matching FireWire DMA APIs that often need both.
