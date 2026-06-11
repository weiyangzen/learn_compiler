# Research: sources/bpf-next/include/linux/surface_aggregator/device.h

Source group: `group-003817-2272506a7e30`
Grouped report: `Docs/researches/groups/group-003817-2272506a7e30_research.md`

## `sources/bpf-next/include/linux/surface_aggregator/device.h`
- Purpose: declares the SSAM bus/client-device abstraction layered on the controller, including device IDs, driver model glue, client registration, and per-device request/notifier helpers.
- Important symbols/config: `ssam_device_uid`, `ssam_device`, `ssam_device_driver`; domain enums distinguish virtual vs Serial Hub devices; `SSAM_DEVICE`, `SSAM_VDEV`, and `SSAM_SDEV` compute match flags and IDs; hot-removal is tracked with `SSAM_DEVICE_HOT_REMOVED_BIT`.
- Dependencies/integration: includes `controller.h` and Linux driver core/property APIs. Drivers probe through `ssam_device_driver`, lookup match data with `ssam_device_get_match{,_data}()`, create children via firmware-node helpers, and reuse client-specific request macros that wrap the controller MD helpers.
- Risks/study notes: hot-removal handling is best-effort only; comments explicitly say races remain and communication can still time out. Matching macros rely on token-pasted constants and `__builtin_choose_expr`, so wrong non-`u8` inputs or misuse outside the intended macros can silently produce bad IDs.
