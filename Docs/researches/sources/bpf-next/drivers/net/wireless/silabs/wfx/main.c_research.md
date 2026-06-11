# Research: sources/bpf-next/drivers/net/wireless/silabs/wfx/main.c

Source group: `group-002911-c85f525e97d8`
Grouped report: `Docs/researches/groups/group-002911-c85f525e97d8_research.md`

## `sources/bpf-next/drivers/net/wireless/silabs/wfx/main.c`
- Purpose: core device bring-up/teardown and mac80211 registration. It defines bands/rates/iface combos, assembles `ieee80211_ops`, loads PDS, negotiates firmware capabilities, subscribes IRQs, and registers the hardware.
- Important symbols: `wfx_rates`, `wfx_2ghz_chantable`, `wfx_ops`, `wfx_send_pds()`, `wfx_init_common()`, `wfx_probe()`, `wfx_release()`, `wfx_core_init()/exit()`, and `wfx_api_older_than()`. Depends broadly on all subsystems: bus, firmware I/O, BH, MIB/HIF layers, mac80211.
- Integration/risk/study notes: this is the integration spine of the driver. Risks include many staged initialization transitions (`poll_irq`, temporary `gpio_wakeup = NULL`, multi-TX confirm enablement), capability/version gating, and PDS parsing assumptions. Study this first when building a mental model of the driver lifecycle.
