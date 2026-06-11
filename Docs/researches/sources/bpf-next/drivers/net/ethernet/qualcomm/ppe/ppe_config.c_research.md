# Research: sources/bpf-next/drivers/net/ethernet/qualcomm/ppe/ppe_config.c

Source group: `group-002629-253c4859593a`
Grouped report: `Docs/researches/groups/group-002629-253c4859593a_research.md`

## `sources/bpf-next/drivers/net/ethernet/qualcomm/ppe/ppe_config.c`
Purpose: the bulk hardware-programming logic for PPE BM/QM/scheduler/RSS/service-code/bridge setup. Important symbols are the large static configuration tables (`ipq9574_ppe_bm_port_config`, `ipq9574_ppe_qm_queue_config`, scheduler configs, scheduler resources), exported helper APIs like `ppe_queue_scheduler_set()`, `ppe_port_resource_get()`, `ppe_sc_config_set()`, `ppe_rss_hash_config_set()`, and the orchestration entry `ppe_hw_config()`. Dependencies are `regmap`, bitfield/bitmap helpers, `ppe_regs.h` macros, and `ppe_config.h` data structures. Risks/study notes: this is configuration-heavy silicon-specific code with many magic constants; correctness depends on register macros matching hardware table widths, and failures usually abort init with one log line but no rollback.
