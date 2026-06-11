# Research: sources/bpf-next/drivers/platform/x86/Makefile

Source group: `group-003078-3f3d703010e1`
Grouped report: `Docs/researches/groups/group-003078-3f3d703010e1_research.md`

## `sources/bpf-next/drivers/platform/x86/Makefile`
- Purpose: build map for x86 platform drivers.
- Important entries: `obj-$(CONFIG_WMI_BMOF) += wmi-bmof.o`, `obj-$(CONFIG_ACER_WIRELESS) += acer-wireless.o`, `obj-$(CONFIG_ACER_WMI) += acer-wmi.o`, plus many other vendor WMI clients.
- Integration role: ties WMI vendor modules to the x86 platform-drivers menu and preserves ordering constraints such as `toshiba_acpi` linking after WMI.
- Risks: ordering comments show some drivers depend on WMI devices existing before their init path runs.
- Study notes: use this file to see which vendor drivers are separate modules versus subdirectories.
