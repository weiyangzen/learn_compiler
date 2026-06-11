# Research: sources/bpf-next/include/uapi/linux/atmioc.h

Source group: `group-003865-d170ec092894`
Grouped report: `Docs/researches/groups/group-003865-d170ec092894_research.md`

## `sources/bpf-next/include/uapi/linux/atmioc.h`
- Purpose: namespace partitioning for ATM ioctl number allocation.
- Important symbols/configuration: ranges like `ATMIOC_PHYCOM`, `PHYTYP`, `PHYPRV`, `SARCOM`, `SARPRV`, `ITF`, `BACKEND`, `CLIP`, `SPECIAL`.
- Dependencies/integration: included by all ATM ioctl-bearing headers.
- Risks: purely numeric, but collisions or misuse across ranges would break driver/userspace interoperability.
- Study notes: useful as a map when reading the many ATM adjunct headers.
