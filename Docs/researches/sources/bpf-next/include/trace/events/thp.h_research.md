# Research: sources/bpf-next/include/trace/events/thp.h

Source group: `group-003860-4d36496ba33d`
Grouped report: `Docs/researches/groups/group-003860-4d36496ba33d_research.md`

## `sources/bpf-next/include/trace/events/thp.h`
- Purpose: tracepoints for transparent huge page / hugepage table manipulation and migration PMD install/removal.
- Important symbols/config: PPC64 Book3S-specific `hugepage_set*` and `hugepage_update*` classes are gated by `CONFIG_PPC_BOOK3S_64`; `migration_pmd` class underlies `set_migration_pmd` and `remove_migration_pmd`.
- Dependencies/integration: uses only simple scalar address/PTE/PMD/PUD values, so it is architecture-sensitive but trace-framework-light.
- Risks/study notes: architecture gating matters here; outside PPC64 the hugepage set/update events do not exist, so tooling must not assume a uniform event set.
