# Research: sources/bpf-next/block/partitions/Kconfig

Source group: `group-000966-d5e349ffd190`
Grouped report: `Docs/researches/groups/group-000966-d5e349ffd190_research.md`

## `sources/bpf-next/block/partitions/Kconfig`
- Purpose: Kconfig menu for enabling partition-table parsers under `CONFIG_BLOCK`.
- Important symbols/config: master toggle `PARTITION_ADVANCED`; per-format booleans such as `MSDOS_PARTITION`, `EFI_PARTITION`, `LDM_PARTITION`, `CMDLINE_PARTITION`, `OF_PARTITION`, plus many architecture-specific legacy formats.
- Dependencies: several entries depend on architecture or other parsers, e.g. BSD/Solaris/UnixWare depend on `MSDOS_PARTITION`; `OF_PARTITION` depends on `OF`; `EFI_PARTITION` selects `CRC32`.
- Integration role: controls which parser objects are compiled and therefore which entries appear in the probing order in `partitions/core.c`.
- Risks/study notes: help text documents intended interoperability and historical limitations; defaults vary by architecture, so parser availability differs across builds.
