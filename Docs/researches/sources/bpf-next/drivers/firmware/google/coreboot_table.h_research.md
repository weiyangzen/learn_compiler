# Research: sources/bpf-next/drivers/firmware/google/coreboot_table.h

Source group: `group-001297-659215880a9a`
Grouped report: `Docs/researches/groups/group-001297-659215880a9a_research.md`

## `sources/bpf-next/drivers/firmware/google/coreboot_table.h`
Purpose: internal API for the coreboot bus. It defines `struct coreboot_device` with a union overlay for known entry types, `struct coreboot_driver`, helpers such as `dev_to_coreboot_device()`, and the `module_coreboot_driver()` registration macro. Dependencies: `linux/coreboot.h` type definitions and standard device model. Integration role: shared contract used by all Google coreboot subdrivers. Study note: the flexible union design lets drivers interpret the same raw table payload as typed records without extra copies.
