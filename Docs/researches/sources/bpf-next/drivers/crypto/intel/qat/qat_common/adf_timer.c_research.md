# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_timer.c

Source group: `group-001242-76b45e148387`
Grouped report: `Docs/researches/groups/group-001242-76b45e148387_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_timer.c`
Purpose/role: host-side periodic timer that drives firmware sync events used by heartbeat/rate-limiting/telemetry on devices using the common timer path. Important symbols: `ADF_DEFAULT_TIMER_PERIOD_MS`, `work_handler()`, `adf_timer_start()`, and `adf_timer_stop()`.
Dependencies/integration: depends on the shared misc workqueue and the admin timer-sync command; stored in `accel_dev->timer` and checked by heartbeat config code. Risks/study notes: it uses `ktime_get_real()`, so wall-clock jumps affect the computed period count; rescheduling happens before the sync command result is checked.
