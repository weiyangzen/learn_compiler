# Research: sources/bpf-next/drivers/infiniband/core/device.c

Source group: `group-001966-cf0772dac51c`
Grouped report: `Docs/researches/groups/group-001966-cf0772dac51c_research.md`

## `sources/bpf-next/drivers/infiniband/core/device.c`
- Purpose: core RDMA/InfiniBand device registry and lifecycle manager. It owns device/client xarrays, registration and teardown flow, per-netns exposure, compat devices, netdev association, event dispatch, and module init/exit.
- Important symbols/configuration: `devices`, `clients`, `rdma_nets` xarrays; marks `DEVICE_REGISTERED`, `DEVICE_GID_UPDATES`, `CLIENT_REGISTERED`, `CLIENT_DATA_REGISTERED`; workqueues `ib_wq`, `ib_unreg_wq`, `ib_comp_wq`, `ib_comp_unbound_wq`; module param `netns_mode` via `ib_devices_shared_netns`.
- Dependencies: driver callbacks in `struct ib_device_ops`; RDMA netlink (`rdma_nl_*`), security cache, MAD/SA/address init, rdmacg, GID/cache/counter helpers, Linux device model, per-net ops, netdevice notifier, xarray/RCU/refcount primitives.
- Integration role: low-level HCAs call `_ib_alloc_device()`, `ib_set_device_ops()`, `ib_register_device()`, and unregister paths; upper-layer clients register with `ib_register_client()` and get add/remove callbacks; userspace and netlink enumerate devices via marks and namespace checks; RoCE/netdev events feed GID and port-state handling.
- Risks: extremely lock- and refcount-heavy; correctness depends on `devices_rwsem`, `clients_rwsem`, `client_data_rwsem`, RCU, and device refs staying in sync. Namespace moves, compat-device mirroring, and async unregister create many race surfaces. Public helpers often assume provider callbacks obey lifetime contracts.
- Study notes: focus on `assign_name() -> setup_device() -> enable_device_and_get() -> ib_device_notify_register()` for bring-up, and `__ib_unregister_device() -> disable_device() -> ib_dealloc_device()` for teardown. `ib_device_set_netdev()` plus `ndev_hash` is the key bridge from RDMA ports to netdev-triggered events.
