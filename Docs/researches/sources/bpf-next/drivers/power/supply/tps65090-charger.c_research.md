# Research: sources/bpf-next/drivers/power/supply/tps65090-charger.c

Source group: `group-003111-d7226dcae3b5`
Grouped report: `Docs/researches/groups/group-003111-d7226dcae3b5_research.md`

## `sources/bpf-next/drivers/power/supply/tps65090-charger.c`
- Purpose/integration: platform charger driver for TI TPS65090 exposing AC presence as a mains power-supply; relies on MFD register helpers from `<linux/mfd/tps65090.h>`, device-tree flag `ti,enable-low-current-chrg`, and either IRQ-driven or polling detection.
- Key points/risks: `tps65090_config_charger()` optionally writes low-current config and unmasks `TPS65090_VACG`; ISR reads status/interrupt registers, enables charging, updates `ac_online`, clears interrupts, and notifies only on edge changes. Polling fallback sets `passive_mode=true` after spawning the thread, so earlier config writes still happen; also the ISR keys AC-online mostly off `intrsts & TPS65090_VACG`, not `status1`.
