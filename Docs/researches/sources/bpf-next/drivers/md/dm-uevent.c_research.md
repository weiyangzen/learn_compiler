# Research: sources/bpf-next/drivers/md/dm-uevent.c

Source group: `group-002083-15edfacdf5e2`
Grouped report: `Docs/researches/groups/group-002083-15edfacdf5e2_research.md`

## `sources/bpf-next/drivers/md/dm-uevent.c`
Purpose: device-mapper uevent construction and dispatch for path-related target events.

Important symbols/configuration:
- `_dm_uevent_type_names[]` maps `enum dm_uevent_type` to `kobject_action` and `DM_ACTION` strings; only `PATH_FAILED` and `PATH_REINSTATED` are defined here.
- `struct dm_uevent` packages mapped-device pointer, action, uevent environment, queue link, and copied DM name/UUID buffers.
- `_dm_event_cache` is a slab cache for `struct dm_uevent`.
- `dm_build_path_uevent()` builds a queued event with `DM_TARGET`, `DM_ACTION`, `DM_SEQNUM`, `DM_PATH`, and `DM_NR_VALID_PATHS`.
- `dm_send_uevents()` finalizes per-event `DM_NAME`/`DM_UUID`, sends `kobject_uevent_env()`, then frees the event.
- `dm_path_uevent()` is the public constructor/queue helper.

Dependencies:
- DM core helpers from `dm.h` and `dm-uevent.h`, especially `dm_next_uevent_seq`, `dm_copy_name_and_uuid`, and `dm_uevent_add`.
- Kernel kobject uevent APIs and slab allocator.

Integration role:
- Decouples event creation from send time: targets can queue DM path events, later flushed by core code that knows the proper `kobject`.
- Preserves per-event metadata even if the mapped device name/uuid must be copied late.

Risks:
- Event creation uses `GFP_ATOMIC`; allocation failure drops the event.
- If `dm_copy_name_and_uuid()` fails because the device is disappearing, the event is silently discarded after an informational log.
- `dm_build_path_uevent()` collapses all add-var failures into `-ENOMEM`, even if underlying failure reasons differ.

Study notes:
- This file is small but important for DM userspace integration; focus on how environment variables are constructed and when they are populated.
- The event list ownership model is simple: queued `elist` nodes are consumed exactly once by `dm_send_uevents()`.
