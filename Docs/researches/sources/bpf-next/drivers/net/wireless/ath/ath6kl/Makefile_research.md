# Research: sources/bpf-next/drivers/net/wireless/ath/ath6kl/Makefile

Source group: `group-002749-5866ec690c2a`
Grouped report: `Docs/researches/groups/group-002749-5866ec690c2a_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath6kl/Makefile`
- Purpose: build composition for ath6kl core and transport modules.
- Important symbols/configuration: `ath6kl_core-y` aggregates protocol, cfg80211, recovery, and transport-common objects; conditional additions include `testmode.o` and `trace.o`; separate module targets `ath6kl_sdio.o` and `ath6kl_usb.o` pull in `sdio.o` and `usb.o`.
- Dependencies: `CONFIG_ATH6KL*`, `CONFIG_NL80211_TESTMODE`, `CONFIG_ATH6KL_TRACING`.
- Integration role: defines the object graph implied by `Kconfig`; `CFLAGS_trace.o := -I$(src)` is required so the tracing framework can find local `trace.h`.
- Risks: trace build relies on local include-path mutation; object ordering can matter for symbol resolution and init sequencing in kernel builds.
- Study notes: this is the quickest index of ath6kl subsystem boundaries: BMI/HIF/HTC/WMI/cfg80211/core/recovery.
