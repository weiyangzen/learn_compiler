# Research: sources/bpf-next/net/dsa/tag_ocelot_8021q.c

Source group: `group-004057-e9ff3abfef0a`
Grouped report: `Docs/researches/groups/group-004057-e9ff3abfef0a_research.md`

## `sources/bpf-next/net/dsa/tag_ocelot_8021q.c`
Purpose: Ocelot-family VLAN-based tagger that reuses `tag_8021q` helpers while preserving operation under VLAN-aware bridging through deferred TX for special cases.

Important symbols/configuration: `struct ocelot_8021q_tagger_private` stores exported tagger data and an xmit worker; `ocelot_xmit()` usually emits an 802.1Q tag with standalone VID plus PCP, but defers PTP/link-local frames via `ocelot_defer_xmit()`. RX delegates to `dsa_8021q_rcv()` then resolves the user port via `dsa_conduit_find_user()`.

Dependencies/integration: depends on `tag_8021q.c`, `<linux/dsa/ocelot.h>`, worker callbacks supplied by the switch driver, and `ocelot_ptp_rew_op()`. Registered as `DSA_TAG_PROTO_OCELOT_8021Q`.

Risks: deferred TX path must exist for PTP/link-local traffic or those packets are dropped; unlike the NPI tagger, source resolution here assumes precise switch/port info from the synthetic VID.

Study notes: this file shows how vendor taggers can become thin wrappers once `tag_8021q` exists.
