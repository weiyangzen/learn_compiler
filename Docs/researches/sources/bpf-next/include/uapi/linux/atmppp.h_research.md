# Research: sources/bpf-next/include/uapi/linux/atmppp.h

Source group: `group-003865-d170ec092894`
Grouped report: `Docs/researches/groups/group-003865-d170ec092894_research.md`

## `sources/bpf-next/include/uapi/linux/atmppp.h`
- Purpose: PPP-over-ATM backend attach config.
- Important symbols/configuration: encapsulation constants and `struct atm_backend_ppp`.
- Dependencies/integration: used with `ATM_SETBACKEND`/`ATM_BACKEND_PPP`.
- Risks: simple but mode-sensitive; encapsulation mismatch breaks PPP framing.
- Study notes: this is one of the smallest ATM backend headers.
