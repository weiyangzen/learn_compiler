# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/Makefile

Source group: `group-002737-286b2596407b`
Grouped report: `Docs/researches/groups/group-002737-286b2596407b_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/Makefile`
- Purpose: defines the ath12k module composition and which source files participate under each config option.
- Important symbols/config: `ath12k-y` lists the always-built core transport/data-path pieces; `ath12k-$(CONFIG_ATH12K_AHB)` adds `ahb.o`; `ath12k-$(CONFIG_PM)` adds `wow.o`; `ath12k-$(CONFIG_ACPI)` adds `acpi.o`; tracing/debugfs/coredump/testmode/thermal are all separately gated. `obj-$(CONFIG_ATH12K) += wifi7/` shows a subordinate build subtree.
- Dependencies/integration: this file is the concrete bridge from Kconfig flags to compilation units. It shows that WoW is generic PM support, not a separate ath12k config symbol, and that ACPI/AHB are additive platform features.
- Risks: object inclusion is highly config-sensitive, so interface headers like `wow.h` and `acpi.h` rely on stubbed APIs to keep common code buildable when features are off. The `CFLAGS_trace.o := -I$(src)` local include tweak is easy to miss if tracing build issues arise.
- Study notes: for unfamiliar ath12k code, this is a good top-down map of subsystem boundaries: firmware/QMI/HTC/HAL, datapath, bus backends, P2P, monitor, debug, PM, and platform integration.
