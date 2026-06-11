# Research: sources/bpf-next/net/tipc/ib_media.c

Source group: `group-004149-c024881aa93f`
Grouped report: `Docs/researches/groups/group-004149-c024881aa93f_research.md`

## `sources/bpf-next/net/tipc/ib_media.c`
- Purpose: InfiniBand media adapter equivalent to the Ethernet adapter.
- Important symbols/config: `TIPC_MAX_IB_LINK_WIN`, address conversion helpers, and exported `ib_media_info`.
- Dependencies/integration: uses `INFINIBAND_ALEN`, shared bearer send/enable/disable callbacks, and bearer broadcast address for broadcast detection.
- Risks: message encoding here copies raw IB address bytes directly, unlike Ethernet’s explicit type/offset header, so interoperability depends on matching decode expectations.
- Study notes: `tipc_ib_addr2str()` prints the full hardware address, and max link window is capped lower than generic max (`500`).
