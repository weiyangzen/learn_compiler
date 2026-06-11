# Research: sources/bpf-next/arch/um/kernel/gprof_syms.c

Source group: `group-000898-25d0d371315e`
Grouped report: `Docs/researches/groups/group-000898-25d0d371315e_research.md`

## `sources/bpf-next/arch/um/kernel/gprof_syms.c`
- Purpose: exports `mcount` for profiling builds.
- Important symbols: `EXPORT_SYMBOL(mcount)`.
- Dependencies/integration: enabled only with `CONFIG_GPROF`.
- Risks/study notes: trivial symbol-export glue.
