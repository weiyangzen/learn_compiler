# Research: sources/bpf-next/drivers/net/phy/aquantia/aquantia_main.c

Source group: `group-002692-70331273f5bb`
Grouped report: `Docs/researches/groups/group-002692-70331273f5bb_research.md`

## `sources/bpf-next/drivers/net/phy/aquantia/aquantia_main.c`
- Purpose: main Aquantia phylib driver for a broad ID set, covering feature discovery, autoneg/forced mode, link-state decoding, firmware fingerprinting, host-interface translation, tunables, stats, LEDs, in-band config, suspend/resume, and model-specific init layers.
- Important symbols: `aqr107_probe()` loads firmware and hwmon; `aqr_gen1/2/3/4_config_init()` model the family evolution; `aqr_translate_interface()` uses firmware fingerprinting to reinterpret certain AQR412C USXGMII images as `10G_QXGMII`; `aqr_gen2_read_global_syscfg()` and `aqr_gen2_fill_interface_modes()` derive host-side interface/rate-adaptation modes from firmware-programmed global config registers.
- Dependencies/integration: central dispatcher for the Aquantia subtree; it relies on helpers from `aquantia_firmware.c`, `aquantia_leds.c`, `aquantia_hwmon.c`, shared header metadata, and many phylib generic C45 helpers. Per-model `phy_driver` entries selectively compose those pieces.
- Risks/study notes: the driver depends heavily on firmware-preserved state, especially interface mode discovery and fingerprint-based quirks. `aqr107_config_mdi()` reads a DT property named `marvell,mdi-cfg-order`, which is notable in an Aquantia driver and worth checking when debugging board data.
