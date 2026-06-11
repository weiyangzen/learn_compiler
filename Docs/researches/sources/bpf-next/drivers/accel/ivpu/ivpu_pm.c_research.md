# Research: sources/bpf-next/drivers/accel/ivpu/ivpu_pm.c

Source group: `group-001014-f382bbd3799d`
Grouped report: `Docs/researches/groups/group-001014-f382bbd3799d_research.md`

## `sources/bpf-next/drivers/accel/ivpu/ivpu_pm.c`
- Purpose: IVPU power-management and recovery engine, covering suspend/resume, runtime PM, reset orchestration, job timeout detection, DCT control, and recovery-trigger work items.
- Important symbols: `ivpu_pm_prepare_cold_boot()` resets software-visible FW/job/IPC state; `ivpu_resume()` powers HW, enables MMU, boots FW, and falls back from warm to cold boot; `ivpu_pm_trigger_recovery()` schedules recovery once; `ivpu_job_timeout_work()` distinguishes OS scheduling full recovery from HWS context abort/reset-engine handling.
- Dependencies: firmware loader/boot, MMU, IPC/JSM, coredump, job and metric-stream cleanup, PCI PM, runtime PM, and tracepoints.
- Integration role: system-level coordinator ensuring resets serialize against submission via `reset_lock`, and ensuring device state is rebuilt after hangs or system/runtime power transitions.
- Risks: many paths continue after partial failures to collect dumps or enter D0i3; timeout policy is tunable via module params and interacts with FW heartbeat semantics; recovery gating relies on atomic flags and delayed work ordering.
- Study notes: runtime suspend disables MMU before entering low power; HWS timeout path does not immediately full-reset, instead dumps state and queues `context_abort_work`; autosuspend is disabled by setting delay `-1` when recovery is disabled.
