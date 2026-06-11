# Research: sources/bpf-next/drivers/misc/amd-sbi/Makefile

Source group: `group-002300-7114e6023942`
Grouped report: `Docs/researches/groups/group-002300-7114e6023942_research.md`

## `sources/bpf-next/drivers/misc/amd-sbi/Makefile`
Purpose: object layout for the AMD SB-RMI driver.
Important symbols: `sbrmi-i2c-objs += rmi-i2c.o rmi-core.o`; optional `rmi-hwmon.o`.
Dependencies: Kbuild and `CONFIG_AMD_SBRMI_HWMON`.
Integration role: shows the split between bus probe, protocol/ioctl core, and hwmon adapter.
Risks: none.
Study notes: resulting module name is `sbrmi-i2c`.
