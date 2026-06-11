# Research: sources/bpf-next/drivers/firmware/google/Makefile

Source group: `group-001297-659215880a9a`
Grouped report: `Docs/researches/groups/group-001297-659215880a9a_research.md`

## `sources/bpf-next/drivers/firmware/google/Makefile`
Build role: maps Kconfig options to objects, with composite `vpd-sysfs-y := vpd.o vpd_decode.o` and an ordering comment that `cbmem.o` must follow `coreboot_table.o`. Integration role: assembles the Google firmware subdrivers and their dependencies. Study note: `GOOGLE_MEMCONSOLE` only builds the shared helper, while frontend modules are selected separately.
