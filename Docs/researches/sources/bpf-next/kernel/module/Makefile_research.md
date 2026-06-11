# Research: sources/bpf-next/kernel/module/Makefile

Source group: `group-003922-40f6d4a308d6`
Grouped report: `Docs/researches/groups/group-003922-40f6d4a308d6_research.md`

## `sources/bpf-next/kernel/module/Makefile`
- Purpose: build manifest for the module subsystem objects.
- Important symbols: unconditional objects `main.o`, `strict_rwx.o`, `kmod.o`; conditional objects tied directly to Kconfig (`dups.o`, `decompress.o`, `signing.o`, `livepatch.o`, `tree_lookup.o`, `debug_kmemleak.o`, `kallsyms.o`, `procfs.o`, `sysfs.o`, `kdb.o`, `version.o`, `tracking.o`, `stats.o`).
- Integration role: maps feature configs to compiled implementation units; `KCOV_INSTRUMENT_main.o := n` explicitly disables KCOV instrumentation for the loader core.
- Risks/study notes: useful index for subsystem decomposition and for locating which configs materially change loader behavior.
