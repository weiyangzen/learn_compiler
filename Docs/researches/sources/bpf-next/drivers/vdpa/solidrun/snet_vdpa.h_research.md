# Research: sources/bpf-next/drivers/vdpa/solidrun/snet_vdpa.h

Source group: `group-003468-79d1d92fb93e`
Grouped report: `Docs/researches/groups/group-003468-79d1d92fb93e_research.md`

## `sources/bpf-next/drivers/vdpa/solidrun/snet_vdpa.h`
Purpose: common data structures and MMIO helpers for the SolidRun vDPA driver.

Important symbols/configuration: `struct snet_vq`, `struct snet`, `struct snet_dev_cfg`, `struct snet_cfg`, and `struct psnet` define per-queue, per-VF, per-device-config, PF-global-config, and PF runtime state; `SNET_CFG_VER()` gates ABI features by negotiated config version; helpers implement 32/64-bit BAR reads/writes with low-half-first ordering.

Dependencies/integration: shared by `snet_main.c`, `snet_ctrl.c`, and `snet_hwmon.c`.

Risks/study notes: `__packed` is used on config structs because they mirror BAR ABI; low-half-first 64-bit access ordering is explicitly part of the firmware contract.
