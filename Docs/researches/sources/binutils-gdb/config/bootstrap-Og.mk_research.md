# Research: sources/binutils-gdb/config/bootstrap-Og.mk

Source group: `group-000166-f214822fe980`
Grouped report: `Docs/researches/groups/group-000166-f214822fe980_research.md`

## `sources/binutils-gdb/config/bootstrap-Og.mk`
Purpose: bootstrap config fragment forcing `BOOT_CFLAGS` to `-Og`.

Important symbols/configuration: strips existing `-O*`, appends `-Og`. Dependencies/integration: make include fragment for alternate bootstrap tuning. Risks/study notes: useful for debuggability, but different optimization profile may change compare behavior.
