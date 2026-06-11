# Research: sources/bpf-next/drivers/net/wireless/ti/wl1251/init.c

Source group: `group-002914-e5ef7440be21`
Grouped report: `Docs/researches/groups/group-002914-e5ef7440be21_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wl1251/init.c`
- Purpose: staged wl1251 firmware/hardware bring-up after boot, covering template reservation, memory map fetch, data-path discovery, RX/TX queue configuration, PHY defaults, coexistence, beacon handling, and power authorization.
- Important symbols/config: `wl1251_hw_init()` is the orchestrator; helpers such as `wl1251_hw_init_mem_config()`, `wl1251_hw_init_tx_queue_config()`, and `wl1251_hw_init_rx_config()` wrap ACX/CMD transactions. TX queue thresholds are derived from `wl->target_mem_map->num_tx_mem_blocks`, and empty firmware templates are reserved with `wl1251_cmd_template_set()` / `wl1251_cmd_vbm()`.
- Dependencies/integration: depends on ACX configurators (`wl1251_acx_*`), command layer (`wl1251_cmd_*`), template structs from `wl12xx_80211.h`, and the shared `wl1251` state (`target_mem_map`, `data_path`, `channel`, `default_key`). This is called from `wl1251_op_start()` in `main.c` after firmware boot.
- Risks/study notes: many ACX calls ignore partial rollback; only `data_path` and `target_mem_map` are freed on late failure. `wl1251_hw_init_tx_queue_config()` does not check return values of `wl1251_acx_ac_cfg()`, so EDCA config failures may be silently missed. `wl1251_hw_init_txq_fill()` hard-codes QoS mapping and percent-based thresholds, so queue sizing is firmware-memory sensitive.
