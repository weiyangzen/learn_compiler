# Research: sources/bpf-next/drivers/gpu/drm/imagination/pvr_power.c

Source group: `group-001698-a0a011bfa226`
Grouped report: `Docs/researches/groups/group-001698-a0a011bfa226_research.md`

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_power.c`
Purpose: manages GPU/FW power transitions, reset recovery, watchdog monitoring, runtime suspend/resume, and multi-domain power sequencing.

Important symbols/configuration:
- `pvr_device_lost()` marks the device lost and unplugs the DRM device.
- `pvr_power_send_command()` sends FW power KCCB commands and polls `power_sync`.
- `pvr_power_fw_disable()` and `pvr_power_fw_enable()` wrap FW stop/start, IRQ handling, idle/power-off requests, and watchdog work scheduling.
- Watchdog path: `pvr_watchdog_kccb_stalled()` and `pvr_watchdog_worker()` detect stalled KCCB progress and escalate to `pvr_power_reset(..., true)`.
- Two platform power-sequence backends are provided: manual clock/reset ops and `pwrseq`-based ops via `struct pvr_power_sequence_ops`.
- `pvr_power_get_clear()` and `pvr_power_clear_error()` attempt runtime-PM recovery before reset.
- `pvr_power_reset()` is the central recovery routine coordinating queues, FW stop/start, hard reset, IRQs, and lost-device handling.
- `pvr_power_domains_init/fini()` attach ordered PM domains and create inter-domain device links.

Dependencies:
- Firmware control: `pvr_fw_start`, `pvr_fw_stop`, `pvr_wait_for_fw_boot`, `pvr_fw_hard_reset`, `pvr_fw_irq_clear`.
- Queue reset hooks: `pvr_queue_device_pre_reset()`, `pvr_queue_device_post_reset()`.
- Runtime PM, reset controller, clocks, pwrseq consumer API, OF power-domain discovery.
- DRM hot-unplug gating via `drm_dev_enter()/exit()`.

Integration role:
- MMU and queue code depend on this file for recovery: MMU flush failure escalates here, and watchdog/reset behavior assumes queue stop/start hooks work correctly.
- Provides both runtime PM callbacks and out-of-band recovery for FW lockups.

Risks:
- `pvr_power_reset()` does `WARN_ON(pvr_power_get_clear(pvr_dev))` but continues regardless, so reset may proceed after a failed power-reference acquisition.
- In `pvr_watchdog_kccb_stalled()`, `has_active_contexts = list_empty(&pvr_dev->queues.active)` is named opposite to its value; the surrounding health-check logic is hard to trust on inspection.
- Timeout/recovery paths are IRQ- and PM-sensitive; a lost device intentionally leaves IRQs disabled, so callers must tolerate permanent failure afterward.
- `pvr_power_device_resume()` only re-enables FW if `fw_dev.booted` was already true, which makes the boot-state contract important.

Study notes:
- The file separates “device rails/clocks/reset” sequencing from “firmware running” state; reset composes both.
- Watchdog logic treats lack of KCCB forward progress as the main liveness signal.
