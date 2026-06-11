# Research: sources/bpf-next/drivers/media/dvb-core/dvbdev.c

Source group: `group-002105-8ed98f30cd48`
Grouped report: `Docs/researches/groups/group-002105-8ed98f30cd48_research.md`

## `sources/bpf-next/drivers/media/dvb-core/dvbdev.c`
Purpose: DVB core device registry. It manages adapters, per-type DVB devices, char-device minors, common open/release helpers, usercopy ioctl marshaling, and optional media-controller graph nodes.

Important symbols/configuration:
- Global registries/locks: `dvb_adapter_list`, `dvb_minors[]`, `dvbdev_register_lock`, `minor_rwsem`, `dvbdev_mutex`.
- `dnames[]` maps `enum dvb_device_type` to user-visible node names.
- Dynamic vs static minor allocation depends on `CONFIG_DVB_DYNAMIC_MINORS`.
- Common entry points: `dvb_register_adapter`, `dvb_unregister_adapter`, `dvb_register_device`, `dvb_remove_device`, `dvb_unregister_device`, `dvb_device_get/put`, `dvb_generic_open/release/ioctl`, `dvb_usercopy`.
- Optional helpers: `dvb_module_probe/release` for I2C subdevices.
- Init/exit: `init_dvbdev()` / `exit_dvbdev()` create the `DVB_MAJOR` char range and `dvb` class.

Dependencies:
- Core kernel device model (`class_create`, `device_create`, `cdev_add`).
- Media controller integration under `CONFIG_MEDIA_CONTROLLER_DVB`.
- I2C subsystem under `CONFIG_I2C`.

Integration role:
- Every higher DVB subsystem in this subset registers its user-facing node through this file.
- `dvb_device_open()` swaps generic file ops to per-device ops and pins the `dvb_device` via kref.
- `dvb_usercopy()` centralizes ioctl argument copying for variable-sized command structs.

Risks:
- Minor/device registration rollback paths are long; media-entity creation and `device_create()` failures must remain in sync with kref/minor bookkeeping.
- `dvb_generic_open()` uses decrementing counters (`users`, `readers`, `writers`) as availability budgets; callers must pair with `dvb_generic_release()`.
- Media graph creation is optional and multi-entity linking has assumptions about entity counts and pad layout.

Study notes:
- For understanding the rest of DVB core, this is the registration backbone.
- `dvb_register_device()` also deduplicates copied `file_operations` per module/type/template to avoid leaks across repeated probe/remove cycles.
