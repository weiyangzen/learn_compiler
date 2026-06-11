# Research: sources/bpf-next/drivers/mtd/parsers/Kconfig

Source group: `group-002345-dcdda060a803`
Grouped report: `Docs/researches/groups/group-002345-dcdda060a803_research.md`

## `sources/bpf-next/drivers/mtd/parsers/Kconfig`
- Purpose/integration: Kconfig menu for MTD partition parsers, exposing parser-specific dependencies/defaults for OF, cmdline, RedBoot, TRX, BCM, AFS, SMEM, Sercomm, etc.
- Dependencies/risks/study: this is the feature-selection matrix for parser objects in `parsers/Makefile`; several entries select helper symbols (`CRC32`, `MTD_PARSER_IMAGETAG`) or default on architecture-specific configs.
