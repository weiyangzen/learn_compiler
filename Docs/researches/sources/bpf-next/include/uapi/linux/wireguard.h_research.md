# Research: sources/bpf-next/include/uapi/linux/wireguard.h

Source group: `group-003885-f8826b20d7ae`
Grouped report: `Docs/researches/groups/group-003885-f8826b20d7ae_research.md`

## `sources/bpf-next/include/uapi/linux/wireguard.h`
Purpose: generated generic-netlink UAPI for WireGuard device/peer/allowed-IP configuration. Important symbols are `WG_GENL_NAME`, `WG_KEY_LEN`, device/peer/allowedip flag enums, attribute enums, and command enum (`GET_DEVICE`, `SET_DEVICE`). No structs are emitted here; integration role is netlink schema constants for user tools and kernel. Risk/study note: auto-generated from YAML, so manual edits are explicitly disallowed and numbering stability matters.
