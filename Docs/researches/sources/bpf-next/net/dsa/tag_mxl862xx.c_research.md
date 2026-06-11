# Research: sources/bpf-next/net/dsa/tag_mxl862xx.c

Source group: `group-004057-e9ff3abfef0a`
Grouped report: `Docs/researches/groups/group-004057-e9ff3abfef0a_research.md`

## `sources/bpf-next/net/dsa/tag_mxl862xx.c`
Purpose: MaxLinear MxL862xx special-tag driver with an 8-byte header encoding sub-interface and CPU ingress/egress port information.

Important symbols/configuration: TX computes `sub_interface = dp->index + 16 - cpu_port`, stores it in word 2, and stores CPU port in word 3; RX validates `ETH_P_MXLGSW`, extracts source port from `MXL862_IGP_EGP`, and preserves hardware-offload mark for non-link-local traffic.

Dependencies/integration: depends on both user-port and CPU-port `dsa_port` objects, DSA etype-header helpers, and `dsa_conduit_find_user()`.

Risks: the sub-interface formula is hardware-specific and easy to misread; RX only uses the encoded port number and ignores other tag words. Source device is assumed to be local switch 0.

Study notes: compare with `tag_mxl-gsw1xx.c`; same ethertype family, different field meanings.
