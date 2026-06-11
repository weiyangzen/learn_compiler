# Research: sources/bpf-next/drivers/accel/habanalabs/common/device.c

Source group: `group-000978-7e6e0c1e1403`
Grouped report: `Docs/researches/groups/group-000978-7e6e0c1e1403_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/common/device.c`
- Purpose: top-level device lifecycle and reset orchestration for the Habanalabs accelerator driver. It owns early/late init, DRM/cdev/debugfs/sysfs exposure, DMA helpers, heartbeat monitoring, process teardown, reset escalation, notifier fanout, and captured error-info bookkeeping.
- Important symbols/configuration:
  - `HL_RESET_DELAY_USEC`, `HL_DEVICE_RELEASE_WATCHDOG_TIMEOUT_SEC`, `MEM_SCRUB_DEFAULT_VAL`.
  - DMA wrappers: `hl_asic_dma_alloc_*`, `hl_asic_dma_map/unmap_sgtable`, `hl_cpu_accessible_dma_pool_*`.
  - Device-state helpers: `hl_device_status()`, `hl_device_operational()`, `hl_ctrl_device_operational()`.
  - Lifecycle core: `device_early_init/fini`, `device_late_init/fini`, `hl_device_init`, `hl_device_fini`, `hl_device_reset`, `hl_device_cond_reset`.
  - Process/release control: `hpriv_release`, `hl_device_release`, `device_kill_open_processes`, watchdog/reset work handlers.
  - Heartbeat and event plumbing: `hl_device_heartbeat`, `hl_eq_heartbeat_event_handle`, `hl_notifier_event_send_all`.
  - Error capture: `hl_capture_*`, `hl_handle_*`, `hl_enable_err_info_capture`.
- Dependencies:
  - Coordinates nearly every subsystem visible in this subset: CS rollback/waits, context management, decoder, VM/MMU, queues/CQs/EQ, debugfs/sysfs, firmware CPU messaging, PCI/DRM/hwmon, and many `asic_funcs` hooks.
- Integration role:
  - This is the orchestration hub. Other files provide subsystem mechanics; `device.c` decides when to initialize them, tear them down, freeze them during reset, expose them to userspace, and notify/reset on failures.
  - Reset flow explicitly interacts with `command_submission.c` (`hl_cs_rollback_all`, wait abortion), `context.c` (`hl_get_compute_ctx`, kernel ctx init/release), `debugfs.c`, and `decoder.c`.
- Risks:
  - Reset flow is highly stateful: `in_reset`, `in_compute_reset`, scheduled hard-reset escalation, reset-on-device-release, watchdog-triggered reset, and firmware-bypass reset can all interact.
  - Hard reset may kill user processes, wait for teardown, and reschedule itself if refs remain; failure paths can leave the device permanently disabled.
  - `hl_device_cond_reset()` may postpone reset behind notifier delivery and a release watchdog; code consuming device state must handle the gap between error detection and actual reset.
  - Initialization intentionally exposes DRM/cdev/debugfs even after some failures (`expose_interfaces_on_err`) so broken devices remain debuggable.
- Study notes:
  - Read init/reset/fini as one state machine, not three unrelated functions.
  - The strongest coupling is between reset and submission: reset blocks new work, rolls back existing CSs, aborts waits, kills processes if needed, then rebuilds kernel context/MMU/queues.
  - Heartbeat logic is split between PQ/EQ health observation and forced reset escalation; the `eq_heartbeat_received` flag is the key latch.
