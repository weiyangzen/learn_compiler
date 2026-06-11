# Research: sources/bpf-next/net/dsa/user.h

Source group: `group-004057-e9ff3abfef0a`
Grouped report: `Docs/researches/groups/group-004057-e9ff3abfef0a_research.md`

## `sources/bpf-next/net/dsa/user.h`
Purpose: declarations and small helpers for DSA user netdevices.

Important symbols/configuration: `struct dsa_user_priv` stores cached CPU-port `.xmit`, GRO cells, owning `dsa_port`, optional netpoll, and tc state list. Exports lifecycle, notifier, tagger, MTU, conduit-change, and VLAN-filtering management functions, plus inline accessors `dsa_user_to_port()` and `dsa_user_to_conduit()`.

Dependencies/integration: included by `user.c` and any DSA core code needing user-device helpers; pulls in bridge/VLAN/netpoll/GRO and DSA types.

Risks/study notes: the cached `xmit` pointer in `dsa_user_priv` is performance-sensitive and must track CPU-port/tagger changes via `dsa_user_setup_tagger()`.
