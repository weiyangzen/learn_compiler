# Research: sources/bpf-next/net/dsa/tag_hellcreek.c

Source group: `group-004057-e9ff3abfef0a`
Grouped report: `Docs/researches/groups/group-004057-e9ff3abfef0a_research.md`

## `sources/bpf-next/net/dsa/tag_hellcreek.c`
Purpose: trailer-tag driver for Hirschmann Hellcreek TSN switches.

Important symbols/configuration: one-byte trailer (`HELLCREEK_TAG_LEN`) appended on TX as a destination port mask; RX reads lower 2 bits as source port and trims the tail. `hellcreek_xmit()` forces software checksum completion before appending, because the switch strips the trailer after checksum generation.

Dependencies/integration: relies on tailroom tagging and `pskb_trim_rcsum()`; marks frames as hardware-forwarded on RX.

Risks: only 2 bits of source port are used, so this is inherently small-port-count hardware; trailer-based tagging can interact badly with checksum offload if the pre-checksum step is skipped.

Study notes: useful contrast with head-inserted taggers; checksum handling is the key behavioral detail.
