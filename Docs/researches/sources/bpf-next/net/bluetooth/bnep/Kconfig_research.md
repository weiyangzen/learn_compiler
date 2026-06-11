# Research: sources/bpf-next/net/bluetooth/bnep/Kconfig

Source group: `group-004030-bdfc26e042e1`
Grouped report: `Docs/researches/groups/group-004030-bdfc26e042e1_research.md`

## `sources/bpf-next/net/bluetooth/bnep/Kconfig`
- Purpose: Build-time configuration for Bluetooth Network Encapsulation Protocol support and optional filters.
- Important symbols/configuration: `BT_BNEP`, `BT_BNEP_MC_FILTER`, `BT_BNEP_PROTO_FILTER`.
- Dependencies: `BT_BREDR`; selects `CRC32`.
- Integration role: Controls whether PAN/BNEP support exists and whether multicast/protocol filter control messages are implemented.
- Risks: Behavior in `core.c`/`netdev.c` changes materially with filter configs; unsupported requests are answered differently.
- Study notes: Filter features are optional rather than always-on, matching BNEP control-plane negotiation behavior.
