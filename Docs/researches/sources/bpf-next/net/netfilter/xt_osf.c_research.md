# Research: sources/bpf-next/net/netfilter/xt_osf.c

Source group: `group-004116-c7d20a678715`
Grouped report: `Docs/researches/groups/group-004116-c7d20a678715_research.md`

## `sources/bpf-next/net/netfilter/xt_osf.c`
- Purpose: IPv4/TCP `osf` match delegating to passive OS fingerprinting.
- Key symbols: `xt_osf_match_packet()` just rejects fragments and forwards everything to `nf_osf_match(...)` with `nf_osf_fingers`.
- Dependencies/integration: depends almost entirely on external OSF code/data; registered only for IPv4 TCP and limited hooks.
- Risks/study notes: this file is just the xtables shim; most behavior lives elsewhere, so study requires the OSF engine and fingerprint store not shown here.
