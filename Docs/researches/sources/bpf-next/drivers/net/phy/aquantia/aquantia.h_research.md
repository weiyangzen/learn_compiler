# Research: sources/bpf-next/drivers/net/phy/aquantia/aquantia.h

Source group: `group-002692-70331273f5bb`
Grouped report: `Docs/researches/groups/group-002692-70331273f5bb_research.md`

## `sources/bpf-next/drivers/net/phy/aquantia/aquantia.h`
- Purpose: shared register definitions, firmware fingerprint helpers, stats descriptors, private structs, and helper prototypes for the Aquantia subtree.
- Important symbols: vendor MMD register namespaces (`VEND1_GLOBAL_*`, thermal/LED/int registers), firmware fingerprint packing macros, `aqr107_hw_stats[]`, `aqr_global_cfg_regs[]`, `enum aqr_rate_adaptation`, and `struct aqr107_priv`.
- Dependencies/integration: consumed by all Aquantia C files; it also hides `aqr_hwmon_probe()` behind `IS_REACHABLE(CONFIG_HWMON)` and exposes firmware/LED/reset helpers to `aquantia_main.c`.
- Risks/study notes: this header encodes a lot of ABI knowledge, especially firmware identity and host-interface mapping. The `aqr107_priv` fields explain several cross-file behaviors: stats shadowing, firmware-based interface translation, LED polarity persistence, and delayed global-config readiness.
