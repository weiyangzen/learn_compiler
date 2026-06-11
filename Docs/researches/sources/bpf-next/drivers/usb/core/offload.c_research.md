# Research: sources/bpf-next/drivers/usb/core/offload.c

Source group: `group-003405-8fc9e7817a94`
Grouped report: `Docs/researches/groups/group-003405-8fc9e7817a94_research.md`

## `sources/bpf-next/drivers/usb/core/offload.c`
- Purpose: tracks whether USB traffic handling has been offloaded to another entity and exposes PM-safe counters/state.
- Important symbols: `usb_offload_get()`, `usb_offload_put()`, `usb_offload_check()`, `usb_offload_set_pm_locked()`.
- Dependencies: runtime PM (`pm_runtime_get_if_active`, `pm_runtime_put_autosuspend`), device refcounting (`usb_get_dev`/`usb_put_dev`), `offload_lock`, and hub child traversal via `usb_hub_for_each_child`.
- Integration role: gives usbcore and PM code a way to prevent or account for device activity that is happening outside the normal driver-submitted URB path.
- Risks: `get/put` only succeed when the device is runtime-active and not `offload_pm_locked`; callers must handle `-EBUSY` and `-EAGAIN`. `usb_offload_check()` requires the device lock and assumes the subtree is PM-locked for correctness.
- Study notes: this is policy state, not transfer machinery; it does not itself start or stop offload, only records it.
