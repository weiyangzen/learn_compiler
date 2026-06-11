# Research: sources/bpf-next/drivers/net/phy/qcom/qca83xx.c

Source group: `group-002701-099c40b489b5`
Grouped report: `Docs/researches/groups/group-002701-099c40b489b5_research.md`

## `sources/bpf-next/drivers/net/phy/qcom/qca83xx.c`
- Purpose: driver for QCA8327/QCA8337 internal switch PHYs, with revision-specific analog tuning, suspend/resume quirks, and basic ethtool statistics.
- Important symbols: `qca83xx_hw_stats[]` defines three counters; `struct qca83xx_priv` accumulates 64-bit software totals; `qca83xx_config_init()` applies revision-dependent magic values; `qca83xx_link_change_notify()` toggles DAC amplitude adjustment for 100M on QCA8327.
- Configuration details: behavior changes by `phydev->dev_flags & QCA8K_DEVFLAGS_REVISION_MASK`; QCA8327 and QCA8337 have different suspend strategies.
- Dependencies: reuses `at803x_debug_reg_*` helpers and generic phylib suspend/reset helpers.
- Integration role: hooks internal switch PHY ports into phylib with chipset-specific initialization and lightweight statistics reporting.
- Risks: revision handling depends on external `dev_flags` correctness; counter accumulation is read-clear style without locking in this file; suspend behavior is highly chip-specific and intentionally avoids full genphy suspend on QCA8327 due to reliability issues.
- Study notes: compact file; most value is in the revision-specific init/suspend logic and in seeing how shared AT803x helper infrastructure extends to switch-integrated PHYs.
