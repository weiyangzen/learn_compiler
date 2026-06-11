# Research: sources/bpf-next/net/dsa/tag_dsa.c

Source group: `group-004057-e9ff3abfef0a`
Grouped report: `Docs/researches/groups/group-004057-e9ff3abfef0a_research.md`

## `sources/bpf-next/net/dsa/tag_dsa.c`
Purpose: Marvell DSA/EDSA tag driver implementing classic 4-byte DSA headers and the 8-byte ethertype-prefixed EDSA form.

Important symbols/configuration: `enum dsa_cmd` and `enum dsa_code` document command/reason semantics; `dsa_xmit_ll()` converts either untagged frames or existing 802.1Q tags into DSA headers and can emit `FROM_CPU` or `FORWARD`; `dsa_rcv_ll()` decodes source device/port, mirror/trap status, trunk/LAG indication, and reconstructs 802.1Q tags when the DSA “tagged” bit is set. `CONFIG_NET_DSA_TAG_DSA` and `CONFIG_NET_DSA_TAG_EDSA` decide which variants register.

Dependencies/integration: uses Marvell constants from `<linux/dsa/mv88e6xxx.h>`, LAG lookup via `dsa_lag_by_id()`, and DSA generic helpers for etype-header insertion/removal and forwarding marks.

Risks: RX logic multiplexes several semantics into the same bits, so reserved TO_CPU codes are dropped conservatively; tag reconstruction updates checksum manually for `CHECKSUM_COMPLETE`; CPU TX behavior changes under `skb->offload_fwd_mark`, using virtual switch-device IDs for bridge offload.

Study notes: this file is more protocol-rich than most taggers and documents the DSA header contract well.
