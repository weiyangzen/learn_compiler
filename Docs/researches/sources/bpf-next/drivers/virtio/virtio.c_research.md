# Research: sources/bpf-next/drivers/virtio/virtio.c

Source group: `group-003508-d576e472e9ef`
Grouped report: `Docs/researches/groups/group-003508-d576e472e9ef_research.md`

## `sources/bpf-next/drivers/virtio/virtio.c`
- Purpose: core virtio bus implementation: device/driver registration, feature negotiation, config-change delivery, PM reset/restore scaffolding, sysfs, and shutdown behavior.
- Important symbols: `register_virtio_device`, `unregister_virtio_device`, `__register_virtio_driver`, `virtio_config_changed`, `virtio_reset_device`, `virtio_device_freeze/restore`, `virtio_device_reset_prepare/done`, `virtio_bus`, sysfs attributes `device/vendor/status/modalias/features`.
- Dependencies: virtio config ops supplied by transports, debug helpers from `virtio_debug.c`, memory-access policy hook from `virtio_anchor.c`, OF helpers, and IDA for unique naming.
- Integration role: central bus glue between transports and device drivers; all virtio drivers in this subset depend on the probe/remove/feature negotiation implemented here.
- Risks: `virtio_check_driver_offered_feature()` hard-`BUG()`s if a driver checks an undeclared feature; feature validation order is strict and failures set `FAILED` status; config-change delivery is deferred/latched under `config_lock`, so driver misuse of disable/enable APIs can lose assumptions about immediate callbacks.
- Study notes: probe flow is: set DRIVER status, read device features, intersect with driver features, preserve transport bits, finalize features, optional driver `validate`, set `FEATURES_OK`, call driver `probe`, then mark `DRIVER_OK` if needed; restore paths largely replay this sequence.
