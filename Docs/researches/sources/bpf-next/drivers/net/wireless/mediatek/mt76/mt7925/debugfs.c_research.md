# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7925/debugfs.c

Source group: `group-002841-86e58d019b81`
Grouped report: `Docs/researches/groups/group-002841-86e58d019b81_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7925/debugfs.c`
- Purpose: MT7925 debugfs controls for register access, firmware logging, queue stats, tx power dumps, PM toggles, and manual reset.
- Important symbols/deps: `mt7925_reg_get/set()` tunnel register access through `mt7925_mcu_regval()`; `mt7925_txpwr()` formats a large `mt7925_txpwr` table pulled by `mt7925_get_txpwr_info()`; `mt7925_pm_set()`, `mt7925_deep_sleep_set()`, and `mt7925_chip_reset()` expose PM and reset controls, with USB explicitly rejected for PM/deep-sleep knobs.
- Integration/risk/study: `mt7925_init_debugfs()` is called after device registration and wires these fops into the common `mt76` debugfs directory. The reset/debug knobs directly affect firmware/chip state, so they are operator-facing escape hatches rather than passive diagnostics.
