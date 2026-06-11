# Research: sources/bpf-next/include/linux/atm.h

Source group: `group-003741-6abdc1c8b840`
Grouped report: `Docs/researches/groups/group-003741-6abdc1c8b840_research.md`

## `sources/bpf-next/include/linux/atm.h`
- Purpose: thin wrapper over ATM UAPI plus compat ioctl helper structure.
- Important symbols: `struct compat_atmif_sioc` under `CONFIG_COMPAT`.
- Dependencies/integration: included by ATM code needing both UAPI definitions and compat translation support.
- Risks/study notes: effectively a bridge header; almost all behavior lives elsewhere.
