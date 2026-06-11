# Research: sources/bpf-next/drivers/mtd/lpddr/Makefile

Source group: `group-002332-287ca1e5bf55`
Grouped report: `Docs/researches/groups/group-002332-287ca1e5bf55_research.md`

## `sources/bpf-next/drivers/mtd/lpddr/Makefile`
- Build glue for the LPDDR subtree: `qinfo_probe.o` behind `CONFIG_MTD_QINFO_PROBE`, `lpddr_cmds.o` behind `CONFIG_MTD_LPDDR`, and `lpddr2_nvm.o` behind `CONFIG_MTD_LPDDR2_NVM`.
- Integration note: `qinfo_probe.o` is the chip probe driver that feeds the command-set implementation in `lpddr_cmds.o`, while `lpddr2_nvm.o` is a separate platform-style driver.
