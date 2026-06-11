# Research: sources/bpf-next/drivers/net/ethernet/amd/pds_core/dev.c

Source group: `group-002387-b06b1ce4deaf`
Grouped report: `Docs/researches/groups/group-002387-b06b1ce4deaf_research.md`

## `sources/bpf-next/drivers/net/ethernet/amd/pds_core/dev.c`
Implements low-level device-command transport and generic device bring-up: status-to-errno translation, firmware heartbeat/running checks, devcmd doorbell/wait logic, identify/reset/init helpers, device info loading, and MSI-X vector reservation. Important symbols are `pdsc_devcmd_locked`, `pdsc_devcmd_wait`, `pdsc_identify`, `pdsc_dev_init`, and `pdsc_dev_uninit`; dependencies are BAR-mapped `info_regs`/`cmd_regs`, the workqueue health checker, and PCI IRQ-vector APIs. Visible risk: `pdsc_devcmd_wait` sets `err = -ETIMEDOUT` on timeout but then unconditionally overwrites `err` from device status, so a timeout can be masked if the completion status reads as success or stale non-timeout data.
