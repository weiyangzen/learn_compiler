# Research: sources/bpf-next/drivers/gpu/drm/radeon/radeon_irq_kms.c

Source group: `group-001790-a3a92a7bc2b6`
Grouped report: `Docs/researches/groups/group-001790-a3a92a7bc2b6_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_irq_kms.c`
- Purpose: KMS interrupt install/uninstall and shared interrupt state management for hotplug, DP work, vblank/pageflip/software-ring interrupts, and HDMI audio format interrupts.
- Important symbols/configuration: `radeon_driver_irq_handler_kms` delegates to per-ASIC `radeon_irq_process`; `radeon_irq_kms_init` initializes vblank, optional MSI, and work items; `radeon_irq_kms_*_get/put` refcount interrupt sources via atomics; `radeon_irq_kms_set_irq_n_enabled` is the low-level enable/disable helper.
- Dependencies/integration/risk notes: integrates DRM vblank, runtime PM, PCI/MSI, hotplug helpers, and per-ASIC `radeon_irq_set/process`. `radeon_msi_ok` contains platform quirks and hard-coded subsystem IDs. Correctness depends on atomic counters plus `irq.lock`; missing paired put/disable calls would leave interrupts enabled.
