# Research: sources/bpf-next/drivers/gpu/host1x/bus.c

Source group: `group-001846-8a9b55e4a612`
Grouped report: `Docs/researches/groups/group-001846-8a9b55e4a612_research.md`

## `sources/bpf-next/drivers/gpu/host1x/bus.c`
- Purpose: implements the host1x logical bus: driver/device/client registration, DT subdevice discovery, composite logical device assembly, client init/exit sequencing, PM reference chaining, and BO pin/unpin cache management.
- Important symbols: global lists and mutexes for `clients`, `drivers`, and `devices`; `struct host1x_subdev` binds DT node to client; `host1x_device_add()/del()` create logical devices from a host1x controller plus `host1x_driver` subdevice matches; exported APIs include `host1x_register()`, `host1x_driver_register_full()`, `__host1x_client_register()`, `host1x_device_init()/exit()`, `host1x_client_suspend()/resume()`, and `host1x_bo_pin()/unpin()`.
- Dependencies: Linux device model, OF matching, debugfs, DMA parameters, host1x public structs/BO cache helpers, and `dev.h`/`bus.h` local infrastructure.
- Integration role: this is the composition layer that turns multiple OF-described engine clients into one logical host1x device per subsystem driver, then binds host1x-specific drivers to those logical devices.
- Risks: lots of list/mutex choreography across global and per-device lists; some recursive DT-add error paths contain `/* XXX cleanup? */`; `host1x_client_suspend()` decrements `usecount` before recursing to parent, so correctness depends on callers balancing resume/suspend; BO cache unpin removes mappings from both cache and BO lists only at final `kref` drop.
- Study notes: two levels of registration exist: physical host1x controllers register with `host1x_register()`, while subsystem drivers register with `host1x_driver_register_full()`. Debugfs `devices` output is a good runtime view of composite device/subdevice state.
