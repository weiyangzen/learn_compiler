# Research: sources/bpf-next/net/x25/x25_facilities.c

Source group: `group-004158-dbcbe5b0c60f`
Grouped report: `Docs/researches/groups/group-004158-dbcbe5b0c60f_research.md`

## `sources/bpf-next/net/x25/x25_facilities.c`
- Purpose: parse, create, negotiate, and clamp X.25 facilities fields.
- Important symbols/config: `x25_parse_facilities()` decodes class A/B/D facilities into `x25_facilities` and `x25_dte_facilities`; `x25_create_facilities()` serializes them; `x25_negotiate_facilities()` merges peer and local preferences; `x25_limit_facilities()` enforces link capability limits.
- Dependencies/integration: used during call setup/accept paths from `af_x25.c` and frame generation in `x25_subr.c`.
- Risks/study notes: parser is length-sensitive and rejects malformed DTE AE facilities; reverse charging negotiation is explicit and can reject calls.
