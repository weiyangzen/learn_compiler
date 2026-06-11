# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn30/dcn30_clk_mgr_smu_msg.c

Source group: `group-001381-fd000500f658`
Grouped report: `Docs/researches/groups/group-001381-fd000500f658_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn30/dcn30_clk_mgr_smu_msg.c`
Generic DAL-SMC transport and wrapper layer. `dcn30_smu_send_msg_with_param()` uses fixed `DAL_MSG/ARG/RESP` MMIO addresses, polls for completion, logs/traces latency, and underpins wrappers for version checks, watermark table transfer, hard min/max setting, DPM queries, deep-sleep DCEFCLK, display count, MALL refresh, external DF C-state allow, and PME workaround. Integration role is foundational for `dcn30_clk_mgr.c`; main risk is that failure handling usually degrades to `false`/0, leaving policy code to detect silent misprogramming.
