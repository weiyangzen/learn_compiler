# Research: sources/bpf-next/drivers/misc/mei/bus.c

Source group: `group-002306-21150615134c`
Grouped report: `Docs/researches/groups/group-002306-21150615134c_research.md`

## `sources/bpf-next/drivers/misc/mei/bus.c`
- Purpose: MEI client-bus implementation plus exported bus-facing APIs for send/recv, enable/disable, DMA map/unmap, GSC command submission, callback registration, and device enumeration.
- Important symbols/config: low-level I/O helpers `__mei_cl_send_timeout()` / `__mei_cl_recv()`, exported wrappers `mei_cldev_*`, workqueue dispatchers for RX/notification, custom `bus_type mei_cl_bus_type`, enumeration helpers `mei_cl_bus_dev_alloc/setup/add/remove/rescan`, and GSC SGL command path `mei_cldev_send_gsc_command()`.
- Dependencies: `client.c` primitives, `mei_dev.h` internal state, device model/bus core, workqueues, sysfs/uevent interfaces, scatter-gather DMA.
- Integration role: this is the abstraction boundary seen by MEI client drivers (`linux/mei_cl_bus.h` users); it also materializes firmware clients as Linux devices on the `"mei"` bus.
- Risks: many APIs assume `device_lock` discipline or active connection state; partial-send logic and vtag/GSC extended-header handling are subtle; lifecycle spans module refs for both bus and hardware parent drivers.
- Study notes: device matching uses UUID, optional rewritten `cldev->name`, and optional version; sysfs exposes `name`, `uuid`, `version`, `modalias`, `max_conn`, `fixed`, `vtag`, and `max_len`.
