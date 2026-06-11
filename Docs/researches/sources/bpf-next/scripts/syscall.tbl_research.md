# Research: sources/bpf-next/scripts/syscall.tbl

Source group: `group-004191-6596a60a354d`
Grouped report: `Docs/researches/groups/group-004191-6596a60a354d_research.md`

## `sources/bpf-next/scripts/syscall.tbl`
- Purpose: declarative syscall-number table for “more recently added architectures,” including ABI variants and compat/native entry points.
- Important symbols/configuration: columns are syscall number, ABI tag, public name, native implementation, optional compat implementation, with comments marking superseded APIs and reserved ranges.
- Dependencies/integration: consumed by the `syscallhdr.sh`, `syscallnr.sh`, and `syscalltbl.sh` generators to produce headers/tables.
- Risks/study notes: ordering and duplication are semantically important; mistakes propagate into generated syscall numbers and dispatch tables. Mixed ABI tags like `common`, `32`, `64`, `time32`, and architecture-specific tags are central to downstream filtering.
