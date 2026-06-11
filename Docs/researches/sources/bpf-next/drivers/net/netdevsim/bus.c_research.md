# Research: sources/bpf-next/drivers/net/netdevsim/bus.c

Source group: `group-002689-d345d0468d85`
Grouped report: `Docs/researches/groups/group-002689-d345d0468d85_research.md`

## `sources/bpf-next/drivers/net/netdevsim/bus.c`
- Purpose: synthetic bus and device-management layer for netdevsim, exposing sysfs bus attributes to create/delete devices, add/remove PF ports, configure SR-IOV VF count, and link/unlink netdevsim interfaces across namespaces.
- Important symbols: global bus state via `nsim_bus_dev_ids`, `nsim_bus_dev_list`, `nsim_bus_enable`, `nsim_bus_devs`; per-device sysfs attrs `sriov_numvfs`, `new_port`, `del_port`; bus attrs `new_device`, `del_device`, `link_device`, `unlink_device`; `nsim_bus_dev_new()` allocates and registers a synthetic device; `nsim_bus_probe()` / `nsim_bus_remove()` delegate to `nsim_drv_probe/remove()`.
- Dependencies: Linux device model, custom bus registration, ida ID management, sysfs attrs, RTNL for cross-netdev linking, namespace lookup by fd, and driver entry points from `dev.c`.
- Integration role: this is the user-facing control plane for instantiating netdevsim devices and topologies without real hardware.
- Risks: parsing is manual via `sscanf`; `link_device`/`unlink_device` manipulate peer pointers and carrier state and rely on RTNL/RCU discipline; lifetime is guarded with release/acquire flags (`init`, `nsim_bus_enable`) and a refcount/completion pair, which is easy to misread.
- Study notes: separate device lifecycle (`new_device`/`del_device`) from port lifecycle (`new_port`/`del_port`) and datapath topology (`link_device`/`unlink_device`). This file only manages scaffolding, not the simulated device internals.
