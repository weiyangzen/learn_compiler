# Research: sources/bpf-next/drivers/net/wireless/ti/wl18xx/conf.h

Source group: `group-002915-5d72391fdd46`
Grouped report: `Docs/researches/groups/group-002915-5d72391fdd46_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wl18xx/conf.h`
Carries wl18xx private configuration schema and versioning constants for external binary config blobs. Important items are `WL18XX_CONF_MAGIC`, `WL18XX_CONF_VERSION`, `WL18XX_CONF_SIZE`, the large `wl18xx_mac_and_phy_params` firmware-copied block, HT mode enum, AP sleep settings, and the `wl18xx_sg_params` index map that aligns with `wlcore_conf.sg.params[]`. Integration role is twofold: runtime defaults in `main.c` and binary config serialization/deserialization in debugfs and firmware-file loading. Risk/study note: many fields are opaque board/PHY tuning bytes; safe modification requires matching TI firmware expectations, not just C type correctness.
