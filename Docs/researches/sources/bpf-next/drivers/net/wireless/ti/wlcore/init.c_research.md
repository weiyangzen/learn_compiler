# Research: sources/bpf-next/drivers/net/wireless/ti/wlcore/init.c

Source group: `group-002916-c491d8aaa3aa`
Grouped report: `Docs/researches/groups/group-002916-c491d8aaa3aa_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wlcore/init.c`
- Purpose: orchestrates firmware/hardware initialization and per-vif mode-specific setup after boot.
- Global init flow: `wl1271_hw_init()` calls chip `hw_init`, reserves template memory, configures firmware memory, fw logger, regdomain, coexistence/PTA, RX/TX/PM/hangover settings, then enables the data path. On late failure it frees `wl->target_mem_map`.
- Template setup: `wl1271_init_templates_config()` pre-allocates firmware template slots, often with large empty payloads to reserve memory. This directly depends on `CMD_SET_TEMPLATE` behavior from `cmd.c`.
- Per-role init: STA paths configure PS, FM coexistence, rate policies, beacon filtering, connection monitoring, beacon/broadcast handling, and signal averaging. AP paths configure rate policies, AP sleep, retry/tx power, optional radar debug, then build AP deauth/null/qos-null templates.
- Per-vif integration: `wl1271_init_vif_specific()` also handles first-AP/first-STA sleep authorization policy, unmasking AP events, default AC/TID setup from `wl->conf.tx`, hardware encryption config, BA policy setup, and chip-specific `init_vif`.
- Dependencies: heavy use of ACX helpers, command helpers, config constants from `conf.h`, and hardware-ops wrappers. Visible logic assumes `wl->conf` has already been loaded and validated elsewhere.
- Risks: initialization order is important because many later steps assume firmware memory/template/rate-policy resources already exist; AP/STA branching mixes power-management and event-mask side effects with role setup; error unwinding is partial and mostly focuses on `target_mem_map`.
- Study notes: `wl1271_hw_init()` is the best top-level map of what wlcore considers required before normal traffic can start; then read `wl1271_init_vif_specific()` to understand how a new interface becomes operational.
