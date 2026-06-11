# Research: sources/bpf-next/drivers/vdpa/solidrun/Makefile

Source group: `group-003468-79d1d92fb93e`
Grouped report: `Docs/researches/groups/group-003468-79d1d92fb93e_research.md`

## `sources/bpf-next/drivers/vdpa/solidrun/Makefile`
Purpose: Kbuild manifest for the SolidRun vDPA driver.

Important symbols/configuration: `obj-$(CONFIG_SNET_VDPA) += snet_vdpa.o`; linked objects are `snet_main.o`, `snet_ctrl.o`, and conditionally `snet_hwmon.o` under `CONFIG_HWMON`.

Dependencies/integration: the driver is split into main PCI/vDPA logic, control-plane transport, and optional hwmon support.

Risks/study notes: hwmon support is optional at build time and also checked at runtime in the driver.
