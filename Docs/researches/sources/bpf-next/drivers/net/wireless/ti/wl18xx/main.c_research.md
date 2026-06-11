# Research: sources/bpf-next/drivers/net/wireless/ti/wl18xx/main.c

Source group: `group-002915-5d72391fdd46`
Grouped report: `Docs/researches/groups/group-002915-5d72391fdd46_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wl18xx/main.c`
This is the wl18xx lower-driver core: it defines default wlcore and wl18xx-private configs, register/partition/clock tables, boot sequence helpers, TX/RX descriptor handling, firmware-status conversion, feature ops, HT/rate logic, module parameters, interface combinations, and platform-driver probe/setup. Key integration points are `wl18xx_ops` (the wlcore family vtable), `wl18xx_setup()` (populates sizes/capabilities/module-param overrides), `wl18xx_boot()` (pre-boot/upload/run/interrupt-enable), and helpers like `wl18xx_identify_chip()`, `wl18xx_conf_init()`, `wl18xx_set_key()`, and `wl18xx_handle_static_data()`. Dependencies span mac80211, cfg80211, firmware loader, runtime wlcore boot/io/tx/rx helpers, and nearly every wl18xx submodule. Risks/study notes: many behaviors are firmware-version or board-config sensitive; module param descriptions and actual defaults are not always aligned; HT capability selection depends on antenna counts and private mode policy; `wl18xx_ops` is mutated at runtime when checksum offload is disabled.
