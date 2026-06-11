# Research: sources/bpf-next/include/uapi/linux/toshiba.h

Source group: `group-003882-36b6e683c50c`
Grouped report: `Docs/researches/groups/group-003882-36b6e683c50c_research.md`

## `sources/bpf-next/include/uapi/linux/toshiba.h`
Legacy Toshiba laptop SMM/ACPI userspace ABI. It exposes device/proc paths, a packed/alignment-sensitive `SMMRegisters` register image, and two ioctls: `TOSH_SMM` and `TOSHIBA_ACPI_SCI`. Dependencies are ioctl macros and the device node contract; integration is direct ioctl traffic to Toshiba-specific drivers. Risks are architecture/alignment sensitivity and implicit register semantics, especially the `eax` restriction for `TOSHIBA_ACPI_SCI`.
