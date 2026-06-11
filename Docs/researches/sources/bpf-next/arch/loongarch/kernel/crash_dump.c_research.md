# Research: sources/bpf-next/arch/loongarch/kernel/crash_dump.c

Source group: `group-000748-9d07666d3c98`
Grouped report: `Docs/researches/groups/group-000748-9d07666d3c98_research.md`

## `sources/bpf-next/arch/loongarch/kernel/crash_dump.c`
- Purpose/keys: implements `copy_oldmem_page()` by `memremap()`ing a PFN, copying via `copy_to_iter()`, then `memunmap()`ing.
- Deps/role: kdump/crash-dump reader for old kernel memory.
- Risks/notes: simple page-at-a-time path; partial copy returns copied byte count, not a hard error, which callers must interpret correctly.
