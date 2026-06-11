# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_device_sysfs.c

Source group: `group-001833-8e0bbe90e4a8`
Grouped report: `Docs/researches/groups/group-001833-8e0bbe90e4a8_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_device_sysfs.c`
Purpose: registers device-level sysfs knobs/status under the PCI device for D3cold VRAM threshold, late-binding firmware versions, and Battlemage PCIe auto-link-downgrade state. Important symbols: `vram_d3cold_threshold_{show,store}`, `lb_fan_control_version_show`, `lb_voltage_regulator_version_show`, `late_bind_attr_is_visible`, `auto_link_downgrade_{capable,status}_show`, `xe_device_sysfs_init()`. Dependencies/integration: depends on `xe_pm_runtime` guard usage, pcode mailbox reads (`xe_pcode_read`, `PCODE_MBOX`), MMIO reads via `xe_root_tile_mmio()`, and platform/SR-IOV gating via `xe->info.platform` and `IS_SRIOV_VF()`. Risks/study notes: visibility callback reads PCODE without an explicit runtime-PM guard in this file, so power-state assumptions matter; Battlemage-only exposure is hard-coded; user writes to VRAM threshold are parsed as raw `u32` MB values and delegated to `xe_pm_set_vram_threshold()` for policy enforcement.
