# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_heartbeat_inject.c

Source group: `group-001242-76b45e148387`
Grouped report: `Docs/researches/groups/group-001242-76b45e148387_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_heartbeat_inject.c`
Purpose/role: fault-injection path that simulates a heartbeat hang by stopping updates, disabling work on a chosen AE/thread, and corrupting the in-memory heartbeat view. Important symbols: `adf_hb_set_timer_to_max()`, `adf_set_hb_counters_fail()`, `adf_heartbeat_inject_error()`, and `MAX_HB_TICKS`.
Dependencies/integration: uses admin heartbeat timer programming, hardware `stop_timer`, arbiter thread disable (`adf_disable_arb_thd()`), random AE/thread selection, and the heartbeat DMA buffer. Risks/study notes: this intentionally leaves the device in a degraded state until recovery/reset; the injected failure depends on the heartbeat checker’s specific “req!=resp and resp unchanged” logic.
