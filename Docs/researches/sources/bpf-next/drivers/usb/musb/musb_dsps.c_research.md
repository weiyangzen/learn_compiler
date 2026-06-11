# Research: sources/bpf-next/drivers/usb/musb/musb_dsps.c

Source group: `group-003446-e22933f2028e`
Grouped report: `Docs/researches/groups/group-003446-e22933f2028e_research.md`

## `sources/bpf-next/drivers/usb/musb/musb_dsps.c`
- Purpose: TI DSPS wrapper glue around MUSB core, with wrapper-register IRQ handling, OTG polling, optional VBUS IRQ, babble workaround support, optional CPPI41 IRQ ack integration, debugfs regdump, and child-device creation from DT.
- Important symbols:
  - Wrapper description `struct dsps_musb_wrapper`.
  - Glue state `struct dsps_glue`.
  - Polling/status path: `dsps_check_status()`, `otg_timer()`, `dsps_mod_timer*()`.
  - IRQ path: `dsps_interrupt()`.
  - Babble handling: `dsps_sw_babble_control()`, `dsps_musb_recover()`.
  - Probe helper: `dsps_create_musb_pdev()`.
- Dependencies/integration:
  - Another child `musb-hdrc` creator, filling `musb_hdrc_platform_data` from DT properties like `mentor,num-eps`, `mentor,ram-bits`, `mentor,power`.
  - Optional VBUS IRQ only for peripheral mode.
  - Optional CPPI41 wrapper IRQ completion ack through `dsps_dma_controller_callback()`.
- Risks:
  - OTG state, PM runtime, timer polling, and wrapper IRQ semantics are tightly coupled.
  - `usbss_base` is ioremapped from parent OF node index 0; correctness depends on DT layout.
  - Wrapper-specific register bitfields are encoded in data tables; wrong match data would be catastrophic.
- Study notes:
  - This file shows the most elaborate wrapper model: generic DT-driven MUSB child creation plus wrapper-side PM/debug/quirk management.
