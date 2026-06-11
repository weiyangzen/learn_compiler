# Research: sources/bpf-next/drivers/siox/siox-core.c

Source group: `group-003284-ee5fe7a4b241`
Grouped report: `Docs/researches/groups/group-003284-ee5fe7a4b241_research.md`

## `sources/bpf-next/drivers/siox/siox-core.c`
- Purpose: SIOX framework core handling bus/device registration, polling thread, protocol framing, status/error tracking, sysfs exposure, and driver binding.
- Key symbols/config: status bits `SIOX_STATUS_*`; `siox_poll()` is the protocol engine; `siox_master_register()/unregister()`, `siox_device_add()/remove()`, `__siox_driver_register()`, and bus/device types define the framework surface.
- Dependencies/integration: works with master implementations via `pushpull`, exposes devices/drivers on `siox_bus_type`, uses sysfs notifications heavily, and emits tracepoints from `trace/events/siox.h`.
- Risks: single polling thread per master with mutable shared buffer; devices are appended/removed while sizes of the aggregate bus buffer are recalculated; watchdog behavior intentionally stops “petting” downstream devices after sync errors, which can cascade disconnect state.
- Study notes: protocol semantics matter: device sync is inferred from counter/type bits, while “connected” additionally requires watchdog health. The bus buffer is a concatenation of all device status/data windows.
