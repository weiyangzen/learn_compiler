# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/core.c

Source group: `group-002742-bee3e9afc54f`
Grouped report: `Docs/researches/groups/group-002742-bee3e9afc54f_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/core.c`
- Purpose: top-level Wi-Fi 7 module initialization and architecture-level DP allocation hooks.
- Important symbols/config: `ath12k_wifi7_arch_init()` allocates `ab->dp` via `ath12k_wifi7_dp_device_alloc()`, `ath12k_wifi7_arch_deinit()` frees it, and module init/exit register both AHB and PCI variants while tolerating one bus family failing.
- Dependencies: Wi-Fi 7 AHB/PCI init APIs, DP allocator, and kernel `module_init/module_exit`.
- Integration role: module entrypoint for the Wi-Fi 7 ath12k split object; it binds bus registration to a Wi-Fi 7-specific datapath object model.
- Risks: init returns success if either AHB or PCI registration succeeds, which is practical but can hide one broken bus path behind warning logs. `ath12k_wifi7_arch_init()` returns `-EINVAL` on alloc failure rather than `-ENOMEM`.
- Study notes: this file is the high-level composition root; it does not perform hardware programming itself.
