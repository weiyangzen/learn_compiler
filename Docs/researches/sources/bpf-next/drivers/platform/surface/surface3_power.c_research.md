# Research: sources/bpf-next/drivers/platform/surface/surface3_power.c

Source group: `group-003077-83c503cf1918`
Grouped report: `Docs/researches/groups/group-003077-83c503cf1918_research.md`

## `sources/bpf-next/drivers/platform/surface/surface3_power.c`
Implements the `MSHW0011` Surface 3 power/battery driver, reverse-engineered from DSDT and SMBus traffic, with an ACPI GSBus OpRegion handler translating AML requests into SMBus reads/writes against `adp1` and `bat0`. Core symbols are the packed ACPI/GSB structs, command/register constants, `_DSM` GUID `3f99e367-6220-4955-8b0f-06ef2ae79412`, `mshw0011_bix()`, `mshw0011_bst()`, polling thread `mshw0011_poll_task()`, and OpRegion handler `mshw0011_space_handler()`. Integration spans ACPI, I2C/SMBus, and a polling-based notification model; risks include partial command support, unsynchronized state booleans like `kthread_running`, and firmware-facing packed ABI code that is sensitive to layout and length mismatches.
