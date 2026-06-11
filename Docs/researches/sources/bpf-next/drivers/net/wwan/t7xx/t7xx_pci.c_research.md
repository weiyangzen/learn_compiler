# Research: sources/bpf-next/drivers/net/wwan/t7xx/t7xx_pci.c

Source group: `group-002923-8e9c6c19b6a2`
Grouped report: `Docs/researches/groups/group-002923-8e9c6c19b6a2_research.md`

## `sources/bpf-next/drivers/net/wwan/t7xx/t7xx_pci.c`
- Purpose: PCI driver entrypoint for the t7xx modem. Owns BAR mapping, DMA mask setup, sysfs knobs, MSI-X setup, suspend/resume/runtime PM, reset/reprobe flow, and module registration.
- Important symbols: sysfs attrs `t7xx_mode` and `t7xx_debug_ports`; PM state machine (`__t7xx_pci_pm_suspend()`, `__t7xx_pci_pm_resume()`); IRQ setup (`t7xx_setup_msix()`, `t7xx_request_irq()`); probe/remove hooks and supported PCI IDs.
- Dependencies/integration: Integrates almost every subsystem: modem ops init/exit, MHCCIF, PCIe MAC ATR/MSI-X programming, state monitor via reprobe, and per-module PM entity callbacks registered by datapath components.
- Risks: Suspend/resume branches on several hardware resume-state values and can enter reprobe, exception, or normal-resume paths; this is a fragile area. `t7xx_mode_store()` uses `sysfs_match_string()` directly on input and accepts only exact strings from `t7xx_mode_names`.
- Study notes: Two levels of PM exist: generic Linux PM and modem-specific H2D/D2H suspend/resume acks over MHCCIF. The sysfs mode knob is operational, not informational only: writing `reset` or `fastboot_switching` triggers device actions.
