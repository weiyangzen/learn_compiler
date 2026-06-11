# Research: sources/bpf-next/include/linux/fsi-occ.h

Source group: `group-003758-9554b61eab0a`
Grouped report: `Docs/researches/groups/group-003758-9554b61eab0a_research.md`

## `sources/bpf-next/include/linux/fsi-occ.h`
Purpose: OCC-over-FSI request/response interface for IBM service processors.
Key symbols/config: OCC response code constants, `OCC_MAX_RESP_WORDS`, `fsi_occ_submit()`.
Dependencies/integration: depends only on `struct device`; likely layered over the broader FSI bus.
Risks/study notes: response buffer sizing is caller-managed via `resp_len`; header exposes protocol status values but not framing format.
