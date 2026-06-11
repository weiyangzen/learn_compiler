# Research: sources/bpf-next/drivers/usb/host/ohci-at91.c

Source group: `group-003434-1ec109050a06`
Grouped report: `Docs/researches/groups/group-003434-1ec109050a06_research.md`

## `sources/bpf-next/drivers/usb/host/ohci-at91.c`
- Purpose: AT91/Atmel/Microchip platform glue for the generic OHCI driver, adding clock control, board-specific VBUS/overcurrent handling, and suspend/resume integration with SFR or SMC firmware hooks.
- Important symbols/config: `struct at91_usbh_data` stores per-port GPIO-backed power/overcurrent state; `struct ohci_at91_priv` stores clocks plus suspend-control metadata; `ohci_at91_hub_control()` and `ohci_at91_hub_status_data()` override generic root-hub behavior to reflect board wiring.
- Dependencies: generic `ohci.h` core, platform clocks, GPIO descriptors, `regmap`/`syscon`, ARM SMCCC, AT91 SFR definitions, and DT properties such as `num-ports` and optional `microchip,suspend-smc-id`.
- Integration role: `usb_hcd_at91_probe()` builds the HCD, maps registers, acquires clocks, sets `ohci->num_ports`, starts the controller clock/reset state, and registers the shared OHCI HCD; PM callbacks stop clocks or use wakeup-aware suspend policy.
- Risks: power and overcurrent behavior are partly synthetic and depend on optional GPIOs/platform data; error handling logs and continues for some GPIO acquisition failures, so feature support can degrade silently; suspend behavior changes depending on whether SMC or syscon support is available.
- Study notes: the interesting parts are not the OHCI core but the glue overrides around `POWER`, `SUSPEND`, and overcurrent reporting; this file assumes the controller is a generic OHCI block with AT91-specific board control around it.
