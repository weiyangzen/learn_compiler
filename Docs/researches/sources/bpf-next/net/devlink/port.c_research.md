# Research: sources/bpf-next/net/devlink/port.c

Source group: `group-004055-d11aa960f609`
Grouped report: `Docs/researches/groups/group-004055-d11aa960f609_research.md`

## `sources/bpf-next/net/devlink/port.c`
- Purpose: implements devlink port object lifecycle, port netlink get/set/new/del/split/unsplit handlers, port-function attribute handling, compatibility helpers, and type/attribute bookkeeping.
- Important symbols/config:
  - `devlink_function_nl_policy` defines handwritten nested parsing for port-function settings; it is richer than the generated common policy and includes `DEVLINK_PORT_FN_ATTR_MAX_IO_EQS`.
  - Lookup helpers: `devlink_port_get_by_index()`, `devlink_port_get_from_attrs/info()`.
  - Netlink formatting: `devlink_nl_port_handle_fill/size()`, `devlink_nl_port_attrs_put()`, `devlink_nl_port_function_attrs_put()`, `devlink_nl_port_fill()`.
  - Port-function capability plumbing:
    - Fill helpers for RoCE, migratable, IPsec crypto/packet, state, HW addr, max IO EQs.
    - Set/validate path via `devlink_port_function_validate()` and `devlink_port_function_set()`.
  - Lifecycle APIs: `devlink_port_init/fini()`, `devl_port_register_with_ops()`, `devl_port_unregister()`, wrapper variants.
  - Type handling: `__devlink_port_type_set()` plus warning-on-timeout machinery for ports left at `DEVLINK_PORT_TYPE_NOTSET`.
  - Attribute setters for PF/VF/SF and generic attrs.
  - Compatibility exports: `devlink_compat_phys_port_name_get()`, `devlink_compat_switch_id_get()`.
- Dependencies: `devl_internal.h`, driver-supplied `devlink_port_ops`, xarray of ports, workqueues, netdevice and IB device types, notifier events.
- Integration role:
  - This is the core per-port userspace ABI implementation behind `DEVLINK_CMD_PORT_*`.
  - It also bridges device-driver objects to legacy netdevice physical-port naming and switch ID queries.
  - `devlink_port_netdevice_event()` keeps devlink port type/netdev metadata synchronized with netdevice lifecycle.
- Risks:
  - Many behaviors depend on optional driver callbacks; validation tries to reject unsupported requested changes early, but getters silently suppress `-EOPNOTSUPP`.
  - State update ordering matters: state is applied last so activation happens after other function attributes.
  - `devlink_nl_port_new_doit()` creates a port via driver op and must manually unwind with `port_del` on reply/build failure.
  - There is concurrency around `type_lock`; serialized fields are read under spinlock during fill and updated on notifier path.
- Study notes: separate three concerns when reading:
  - registration/lifecycle of `struct devlink_port`
  - netlink serialization and mutation
  - type/attribute synchronization with netdevice world
