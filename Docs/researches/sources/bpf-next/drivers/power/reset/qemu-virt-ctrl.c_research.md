# Research: sources/bpf-next/drivers/power/reset/qemu-virt-ctrl.c

Source group: `group-003099-cc195153bada`
Grouped report: `Docs/researches/groups/group-003099-cc195153bada_research.md`

## `sources/bpf-next/drivers/power/reset/qemu-virt-ctrl.c`
Purpose: sys_off driver for QEMU’s `virt-ctrl` machine device.

Important symbols/config: writes `CMD_RESET` or `CMD_HALT` to `VIRT_CTRL_REG_CMD`; `virt_ctrl_write32()` is endian-aware. A reboot notifier also maps `SYS_HALT` to `CMD_HALT`.

Dependencies/integration: platform-device ID table, MMIO, sys_off handlers, and reboot notifier.

Risks/study notes: `VIRT_CTRL_REG_FEATURES` exists but is unused, so the driver assumes the command register semantics are always present.
