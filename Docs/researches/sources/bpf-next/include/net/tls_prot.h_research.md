# Research: sources/bpf-next/include/net/tls_prot.h

Source group: `group-003841-c7f766a5d2b3`
Grouped report: `Docs/researches/groups/group-003841-c7f766a5d2b3_research.md`

## `sources/bpf-next/include/net/tls_prot.h`

- Purpose: pure TLS protocol constant definitions for record types and alert codes.
- Important symbols/configuration: `TLS_RECORD_TYPE_*`, `TLS_ALERT_LEVEL_*`, `TLS_ALERT_DESC_*`.
- Dependencies: consumer code can avoid hard-coded numeric protocol values.
- Integration role: internal shared vocabulary for protocol parsing/reporting paths.
- Risks/study notes: header is intentionally declarative; if IANA assignments evolve, consumers need synchronized updates here.
