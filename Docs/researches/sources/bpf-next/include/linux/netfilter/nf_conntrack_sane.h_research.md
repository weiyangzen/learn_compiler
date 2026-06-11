# Research: sources/bpf-next/include/linux/netfilter/nf_conntrack_sane.h

Source group: `group-003792-5472d9d177cb`
Grouped report: `Docs/researches/groups/group-003792-5472d9d177cb_research.md`

## `sources/bpf-next/include/linux/netfilter/nf_conntrack_sane.h`
- Purpose: minimal helper-state definition for SANE scanner protocol tracking.
- Key symbols: `SANE_PORT`, `sane_state`, `nf_ct_sane_master`.
- Dependencies/integration: expected to be embedded once per master conntrack entry by the SANE helper.
- Risks/study notes: state machine is intentionally tiny; any behavior detail must live in the implementation, not this header.
