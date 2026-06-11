# Research: sources/bpf-next/net/dsa/tag_none.c

Source group: `group-004057-e9ff3abfef0a`
Grouped report: `Docs/researches/groups/group-004057-e9ff3abfef0a_research.md`

## `sources/bpf-next/net/dsa/tag_none.c`
Purpose: no-op tagger for switches without hardware tag support.

Important symbols/configuration: `dsa_user_notag_xmit()` returns the original SKB unchanged; only `.xmit` is defined in `none_ops`.

Dependencies/integration: registered as `DSA_TAG_PROTO_NONE`; comment explicitly warns this should not be used for new switches and points readers to `tag_8021q.c`.

Risks/study notes: intentionally minimal. Important mainly as a fallback/legacy protocol registration.
