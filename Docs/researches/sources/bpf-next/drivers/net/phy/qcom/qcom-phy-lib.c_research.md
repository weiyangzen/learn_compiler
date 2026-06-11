# Research: sources/bpf-next/drivers/net/phy/qcom/qcom-phy-lib.c

Source group: `group-002701-099c40b489b5`
Grouped report: `Docs/researches/groups/group-002701-099c40b489b5_research.md`

## `sources/bpf-next/drivers/net/phy/qcom/qcom-phy-lib.c`
- Purpose: shared Qualcomm PHY helper library for debug-register access, WoL, interrupts, status parsing, MDI/MDIX control, downshift tunables, cable diagnostics, LED register primitives, and counter aggregation.
- Important symbols: `at803x_debug_reg_read/mask/write()` abstract the vendor debug register window; `at803x_set_wol()/at8031_set_wol()/get_wol()` implement common WoL behavior; `at803x_config_intr()/handle_interrupt()` implement standard interrupt flow; `at803x_read_status()` and `at803x_read_specific_status()` are reused by multiple drivers; `qca808x_*` LED/cable/stat helpers are exported for sibling drivers.
- Dependencies: depends on constants/prototypes from `qcom.h`, phylib, ethtool netlink helpers, and MDIO MMD accessors.
- Integration role: this is the glue layer that prevents substantial duplication across `at803x.c`, `qca808x.c`, and `qca807x.c`.
- Risks: helpers often assume common Qualcomm register semantics; several functions intentionally trigger disruptive resets (`at803x_prepare_config_aneg`, downshift change via `phy_init_hw`), so callers must understand side effects.
- Study notes: this file is the best entry point for understanding cross-family commonality. Many exported helpers correspond directly to function pointers in per-chip `phy_driver` tables.
