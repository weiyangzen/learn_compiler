# Research: sources/bpf-next/drivers/dpll/dpll_core.c

Source group: `group-001276-2ba960de1bc0`
Grouped report: `Docs/researches/groups/group-001276-2ba960de1bc0_research.md`

## `sources/bpf-next/drivers/dpll/dpll_core.c`
Purpose: core in-kernel DPLL object model and registration layer. It owns DPLL devices/pins, cross-references between them, notifier delivery, refcount tracking, and exported APIs used by DPLL drivers and related subsystems.

Important symbols/configuration:
- Global containers: `dpll_device_xa`, `dpll_pin_xa`, `dpll_lock`, notifier chain, and `dpll_pin_idx_ida`.
- Internal registration objects (`dpll_device_registration`, `dpll_pin_registration`) decouple object lifetime from per-driver ops/priv registrations.
- Device/pin lifetime is explicit: `dpll_device_get/put`, `dpll_pin_get/put`, and internal `__dpll_*_hold/__put` with optional `ref_tracker`.
- Cross-links are represented as `struct dpll_pin_ref` in xarrays: device->pins, pin->dplls, pin->parents, pin->reference-sync peers.
- Registration APIs cover direct pin-on-dpll registration, pin-on-pin registration for mux hierarchies, firmware-node association, netdev pin assignment, and notifier registration.
- Creation/deletion/change notifications are delegated to netlink helpers like `dpll_device_create_ntf()`, `dpll_pin_create_ntf()`, and `__dpll_pin_change_ntf()`.

Dependencies/integration:
- Depends on xarray, ida, refcount, RCU, notifier, firmware node, netdevice RTNL, and the unseen `dpll_netlink.*` / `dpll_nl.h`.
- `register_dpll_notifier()` exposes a raw notifier chain for in-kernel listeners.
- Public object lookup includes `dpll_device_get_by_id()` and `fwnode_dpll_pin_find()`.

Risks:
- Reference and registration semantics are intricate: objects can exist unregistered, have multiple registrations, and hold cross-references that themselves carry tracker-backed refs.
- Notification ordering matters: unregister paths call delete notifications before internal unlinking; failed hierarchical registration unwinds with paired delete notifications.
- `dpll_pin_on_pin_unregister()` iterates `pin->dpll_refs` while unregistering from those same refs; correctness depends on xarray iteration semantics and internal removal order.
- Dynamic pin indices are remapped above `INT_MAX`; callers must not pass arbitrary large values.
- Netdev pin assignment uses RTNL and RCU pointer updates but does not itself take DPLL refs; lifetime safety depends on the broader object lifecycle rules.

Study notes:
- The most useful reading path is: allocation/get APIs, register/unregister APIs, then xarray ref helper pairs `dpll_xa_ref_pin_add/del` and `dpll_xa_ref_dpll_add/del`.
- Distinguish object existence from subsystem registration: xarray presence is not the same as the `DPLL_REGISTERED` mark.
- `CONFIG_DPLL_REFCNT_TRACKER` only augments diagnostics; the logical refcount model works without it.
