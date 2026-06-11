# Research: sources/bpf-next/drivers/net/phy/aquantia/aquantia_leds.c

Source group: `group-002692-70331273f5bb`
Grouped report: `Docs/researches/groups/group-002692-70331273f5bb_research.md`

## `sources/bpf-next/drivers/net/phy/aquantia/aquantia_leds.c`
- Purpose: LED offload helper layer for Aquantia PHYs, implementing brightness, trigger capability filtering, trigger read/write, and polarity handling.
- Important symbols: `supported_triggers` defines the accepted netdev LED trigger space; `aqr_phy_led_hw_control_set/get()` translate between trigger bitmaps and `VEND1_GLOBAL_LED_PROV_*` bits; polarity is carried through `aqr107_priv` so reset can restore it.
- Dependencies/integration: these helpers are called directly from the `.led_*` hooks in `aquantia_main.c`. Register addresses and `AQR_MAX_LEDS` come from the shared header.
- Risks/study notes: active-low/high requests are remembered in software, not read back from hardware, so reset recovery depends on `aqr_gen1_config_init()` running. Trigger support is permissive for combinations, but only within the declared bitmap.
