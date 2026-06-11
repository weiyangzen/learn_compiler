# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_heartbeat.c

Source group: `group-001242-76b45e148387`
Grouped report: `Docs/researches/groups/group-001242-76b45e148387_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_heartbeat.c`
Purpose/role: implements heartbeat allocation, timer configuration, status polling, counter validation, firmware hang detection, and fatal-error escalation. Important symbols: `validate_hb_ctrs_cnt()`, `adf_heartbeat_check_ctrs()`, `get_timer_ticks()`, `check_ae()`, `adf_hb_get_status()`, `adf_heartbeat_status()`, `adf_heartbeat_init/start/shutdown()`, and `ADF_HB_EMPTY_SIG`.
Dependencies/integration: depends on config (`adf_cfg_*`), clock, admin commands, device lifecycle/status bits, DMA memory, and optional arbiter-thread disabling via hardware hooks. Risks/study notes: `adf_hb_get_status()` mutates `hw_device->num_hb_ctrs` at runtime after inspecting DMA memory, so the heartbeat buffer format is partly auto-detected; `adf_init.c` calls `adf_heartbeat_init()` without checking its return value, and the code assumes a single `PAGE_SIZE` DMA block is enough for live stats, history, and fail counters.
