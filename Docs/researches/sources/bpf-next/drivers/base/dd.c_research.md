# Research: sources/bpf-next/drivers/base/dd.c

Source group: `group-001054-89e09c621558`
Grouped report: `Docs/researches/groups/group-001054-89e09c621558_research.md`

## `sources/bpf-next/drivers/base/dd.c`
- Purpose: core device/driver binding logic: deferred probing, synchronous/asynchronous probing, sysfs binding links, and unbind/remove flows.
- Important symbols: deferred probe state (`deferred_probe_pending_list`, `deferred_probe_active_list`, `driver_deferred_probe_trigger()`), probe path (`driver_probe_device()`, `really_probe()`), attach APIs (`device_attach()`, `driver_attach()`, `device_driver_attach()`), and detach APIs (`device_release_driver()`, `driver_detach()`).
- Configuration/boot knobs: `deferred_probe_timeout=` kernel param, `driver_async_probe=` kernel param, `CONFIG_DEBUG_TEST_DRIVER_REMOVE` re-probe test path, `CONFIG_DEV_COREDUMP` adds per-device `coredump` sysfs entry.
- Dependencies: bus callbacks (`match`, `probe`, `remove`, DMA hooks), pinctrl binding, runtime PM, PM domains, device links, async framework, debugfs, and deferred/fw_devlink coordination (`fw_devlink_drivers_done()`, `fw_devlink_probing_done()`).
- Integration role: this file is the central execution engine behind bus matching and probe ordering. `driver_register()`/`device_add()` elsewhere ultimately rely on these routines to make device-driver pairing happen.
- Risks / study notes: probe failures are returned as positive inverted errno values from `really_probe()` so callers can distinguish probe failure from framework errors; multi-threaded deferred probing has an explicit trigger-count race workaround; async probing is split into two passes to avoid stale driver pointers from `bus_for_each_drv()`; unbind paths must respect parent-lock requirements and consumer device-links to avoid lock/order bugs.
