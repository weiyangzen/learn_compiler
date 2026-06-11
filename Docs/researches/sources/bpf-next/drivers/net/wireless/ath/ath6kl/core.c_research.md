# Research: sources/bpf-next/drivers/net/wireless/ath/ath6kl/core.c

Source group: `group-002749-5866ec690c2a`
Grouped report: `Docs/researches/groups/group-002749-5866ec690c2a_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath6kl/core.c`
- Purpose: ath6kl core module bootstrap/teardown and module-parameter handling.
- Important symbols/configuration: module params `debug_mask`, `suspend_mode`, `wow_mode`, `uart_debug`, `uart_rate`, `ath6kl_p2p`, `testmode`, `recovery_enable`, `heart_beat_poll`; `ath6kl_core_init()` sequences HTC attach, workqueue creation, BMI init, power-on, target-info fetch, firmware fetch, WMI init, buffer/cookie setup, hardware start, cfg80211/debugfs registration, initial `wlan%d` interface creation, and optional recovery setup; `ath6kl_core_create()` allocates and initializes the top-level `struct ath6kl`.
- Dependencies: `core.h`, Linux module infrastructure, BMI/HIF/HTC/WMI/cfg80211/debug/recovery helpers, and firmware-fetch/hardware-start routines defined elsewhere.
- Integration role: root orchestrator that converts a bus-probed device into a live ath6kl stack. Exported helpers `ath6kl_core_tx_complete()` and `ath6kl_core_rx_complete()` bridge bus/HIF completion into HTC.
- Risks: long failure-unwind chain with many owned resources; correctness depends on matching cleanup order. Several compatibility behaviors are firmware-version gated and silently force capability bits for older AR6004 firmware.
- Study notes: read `ath6kl_core_create()` for data-structure initialization, then `ath6kl_core_init()` for boot order. The module parameters materially affect suspend policy, P2P enablement, UART debug, and recovery behavior.
