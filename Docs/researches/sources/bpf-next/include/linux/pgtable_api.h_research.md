# Research: sources/bpf-next/include/linux/pgtable_api.h

Source group: `group-003798-74f91a17cb5f`
Grouped report: `Docs/researches/groups/group-003798-74f91a17cb5f_research.md`

## `sources/bpf-next/include/linux/pgtable_api.h`
- Purpose: compatibility/aggregation header that simply re-exports `linux/pgtable.h`.
- Important symbols/config: no symbols beyond the include itself.
- Dependencies/integration: any user including `pgtable_api.h` gets the full generic page-table API surface from `pgtable.h`.
- Risks/study notes: no local logic; only relevant if include layering or include-name stability matters.
