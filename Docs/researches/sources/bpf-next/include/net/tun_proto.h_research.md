# Research: sources/bpf-next/include/net/tun_proto.h

Source group: `group-003841-c7f766a5d2b3`
Grouped report: `Docs/researches/groups/group-003841-c7f766a5d2b3_research.md`

## `sources/bpf-next/include/net/tun_proto.h`

- Purpose: defines compact one-byte tunnel next-protocol values and Ethernet protocol conversion helpers.
- Important symbols/configuration: `TUN_P_*` constants and bidirectional converters `tun_p_to_eth_p()` / `tun_p_from_eth_p()`.
- Dependencies: Ethernet protocol constants from `<linux/if_ether.h>`.
- Integration role: used by VXLAN-GPE/NSH-style encapsulations that carry compact protocol IDs instead of full Ethertypes.
- Risks/study notes: unmapped values return `0`, so callers must treat `0` as invalid/unknown and not as a valid protocol.
