# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192du/hw.c

Source group: `group-002868-703b851e64a7`
Grouped report: `Docs/researches/groups/group-002868-703b851e64a7_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192du/hw.c`
- Purpose: main hardware-init, mode-control, beacon/control-register, queue/LLT, and shutdown logic for the USB 8192DU variant.
- Important symbols/config: init helpers for reserved pages, LLT table, queue priorities, WMAC/EDCA/adaptive controls, `_rtl92du_init_power_on`, `rtl92du_hw_init`, media-status handling, BSSID filtering, beacon setup, interrupt stubs, and full adapter poweroff in `_rtl92du_poweroff_adapter`/`rtl92du_card_disable`.
- Dependencies: shared rtl8192d common helpers for MAC coexistence, PHY/RF config, firmware commands, LLT writes, IQK/LCK, security CAM, beacon control, and USB transport state (`rtl_usb`).
- Integration role: this is the USB variant’s central lifecycle file, equivalent to the PCI `sw.c`+`hw.c` bring-up/shutdown path, and it orchestrates PHY/RF/firmware/queue initialization order.
- Risks: long sequencing-heavy init and teardown with many magic register writes; several branches depend on `macphymode`, endpoint count, queue selection, and band. A failed step often returns early after partial init. Interrupt enable/disable/update are intentionally empty, so behavior relies on USB polling/URB flow elsewhere.
- Study notes: start with `rtl92du_hw_init`; it shows the actual bring-up order: MAC power-on -> LLT -> firmware -> MAC/queue config -> BB -> RF -> BB/RF post-config -> security -> IQK/LCK -> DM init.
