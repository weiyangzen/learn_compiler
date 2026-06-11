# Research: sources/bpf-next/drivers/net/wireless/ath/ath5k/sysfs.c

Source group: `group-002749-5866ec690c2a`
Grouped report: `Docs/researches/groups/group-002749-5866ec690c2a_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath5k/sysfs.c`
- Purpose: exposes ANI tuning/debug state through sysfs.
- Important symbols: macro families `SIMPLE_SHOW_STORE` and `SIMPLE_SHOW` generate `device_attribute`s bound to `struct ath5k_hw`; exported knobs cover `ani_mode`, noise immunity, spur immunity, firstep level, OFDM/CCK weak-signal detection, plus read-only maxima.
- Dependencies: Linux sysfs/device APIs, `ath5k.h`, `reg.h`, ANI helpers like `ath5k_ani_init()` and `ath5k_ani_set_*`.
- Integration role: debug/operator surface under sysfs group `"ani"`, created by `ath5k_sysfs_register()` and removed by `ath5k_sysfs_unregister()`.
- Risks: store handlers accept any integer parsed by `kstrtoint()` and defer validation to lower layers; no locking is visible here, so safety depends on called ANI routines.
- Study notes: this file is interface glue, not policy. The macros are worth expanding mentally once because they establish the common pattern for all attributes.
