# Research: sources/bpf-next/include/linux/mhi.h

Source group: `group-003784-d3637f64b641`
Grouped report: `Docs/researches/groups/group-003784-d3637f64b641_research.md`

## `sources/bpf-next/include/linux/mhi.h`
Purpose: primary host-side public API for the MHI bus, defining controller/device/driver objects, configuration tables, state enums, and transfer/power-management entry points.

Important symbols/configuration:
- Core enums define callback reasons (`enum mhi_callback`), transfer flags, device/channel types, execution environments, MHI states, event-ring data types, and doorbell burst modes.
- `struct mhi_channel_config`, `struct mhi_event_config`, and `struct mhi_controller_config` are static configuration inputs for controller registration.
- `struct mhi_controller` is the central host controller object with MMIO bases, firmware/rddm image state, channel/event/context tables, PM state, locks, workqueues, and controller callbacks.
- `struct mhi_device`, `struct mhi_driver`, `struct mhi_result`, `struct mhi_buf`, and `struct image_info` define bus-facing device/driver and buffer contracts.

Dependencies: pulls in generic kernel device, DMA, skb, locking, waitqueue, workqueue, and slab types. It forward-declares internal MHI ring/context objects, so the header is both public API and an interface boundary to hidden implementation.

Integration role:
- Bus/controller lifecycle: `mhi_alloc_controller`, `mhi_register_controller`, `mhi_prepare_for_power_up`, `mhi_sync_power_up`, `mhi_power_down`, suspend/resume helpers.
- Client driver lifecycle: `__mhi_driver_register`, `mhi_driver_unregister`, `module_mhi_driver`.
- Data path: `mhi_prepare_for_transfer`, `mhi_queue_buf`, `mhi_queue_skb`, queue fullness/free-desc queries.
- Recovery/debug path: RDDM download, forced RDDM mode, SOC reset, exec-env/state queries.

Risks:
- `struct mhi_controller` is large and callback-heavy; partial initialization bugs are likely catastrophic.
- Several fields are marked “required” only in comments, so validation must happen in implementation, not via types.
- Locking/PM state (`pm_mutex`, `pm_lock`, atomics, waitqueue, transition lists) suggests concurrency hazards around power transitions and ring access.
- `struct image_info` uses a flexible array with `__counted_by(entries)`; mismatched allocation sizes would be memory-corrupting.

Study notes: this header is the authoritative map of host-side MHI responsibilities. Read it alongside controller registration and PM implementation to understand which callbacks are mandatory versus optional.
