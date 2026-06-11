# Research: sources/bpf-next/drivers/macintosh/adb.c

Source group: `group-002068-3fe36ad6bad3`
Grouped report: `Docs/researches/groups/group-002068-3fe36ad6bad3_research.md`

## `sources/bpf-next/drivers/macintosh/adb.c`
- Purpose: Core Apple Desktop Bus layer: controller selection, bus reset/probe, device-handler registration, input dispatch, PM interactions, and `/dev/adb`.
- Important symbols/config: `adb_driver_list[]`, `adb_controller`, `adb_handler[]`, `adb_reset_bus()`, `adb_request()`, `adb_register()/adb_unregister()`, char device major `56`.
- Dependencies/integration: controller backends implement `struct adb_driver`; clients subscribe via `adb_client_list` notifier or register per-device handlers; PM uses a tiny platform device/driver pair.
- Risks/study notes: concurrency is intricate, using both `adb_handler_mutex` and `adb_handler_lock`; error paths in `adbdev_init()` are partial; `/dev/adb` writes can block on probe/reset semaphore state.
