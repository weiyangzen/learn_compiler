# Research: sources/bpf-next/drivers/w1/slaves/Makefile

Source group: `group-003511-821960f945a0`
Grouped report: `Docs/researches/groups/group-003511-821960f945a0_research.md`

## `sources/bpf-next/drivers/w1/slaves/Makefile`
Purpose: maps `CONFIG_W1_SLAVE_*` symbols to object files for each slave family module. Dependencies are the matching Kconfig symbols and the per-family source files. Integration role: this is the build glue that decides which family handlers are compiled into the kernel or modules. Study note: `w1_ds2433.o` is the shared implementation for both DS2433 and DS28EC20 family IDs, and `w1_smem.o`/`w1_therm.o` cover multi-family registrations internally.
