# Research: sources/bpf-next/net/netfilter/xt_HL.c

Source group: `group-004115-164fb4d47bb4`
Grouped report: `Docs/researches/groups/group-004115-164fb4d47bb4_research.md`

## `sources/bpf-next/net/netfilter/xt_HL.c`
- Purpose: IPv4 `TTL` and IPv6 `HL` targets that set/increment/decrement hop limit values.
- Key symbols: `ttl_tg()`, `hl_tg6()`, family-specific checkers validating mode and nonzero increment/decrement amount.
- Dependencies: IPv4 checksum fixup via `csum_replace2`; IPv6 requires no header checksum adjustment.
- Integration role: header mangling target in `mangle`, often used for hop-count policy or path hiding.
- Risks/study notes: arithmetic saturates to `[0,255]`; IPv4 unknown mode falls back to leaving TTL unchanged rather than dropping.
