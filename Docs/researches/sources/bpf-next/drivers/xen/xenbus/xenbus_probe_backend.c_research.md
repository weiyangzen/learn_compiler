# Research: sources/bpf-next/drivers/xen/xenbus/xenbus_probe_backend.c

Source group: `group-003521-bce6b9e597f6`
Grouped report: `Docs/researches/groups/group-003521-bce6b9e597f6_research.md`

## `sources/bpf-next/drivers/xen/xenbus/xenbus_probe_backend.c`
- Purpose: backend-half Xenbus bus definition and enumeration logic for paths under `backend/...`.
- Important symbols: `backend_bus_id`, `xenbus_backend` bus descriptor, `be_watch`, `read_frontend_details`, `__xenbus_register_backend`, notifier callback `backend_probe_and_watch`, shrinker callback `backend_shrink_memory_count`.
- Dependencies: Xenbus core helpers from `xenbus_probe.c`, backend Xenstore layout, notifier registration when xenstore becomes ready, optional driver reclaim hook.
- Integration role: defines the `"xen-backend"` bus, generates modaliases `xen-backend:<type>`, enumerates backend instances, and watches the `backend` Xenstore subtree for hotplug/removal.
- Extra behavior: exposes `xenbus_dev_is_online()` helper and installs a shrinker that opportunistically invokes per-driver `reclaim_memory` callbacks under memory pressure.
- Risks: backend bus IDs depend on readable `frontend-id` and `frontend` nodes; watch callbacks assume xenstore tree layout; shrinker path uses `down_trylock` and may skip reclaim if devices are busy.
- Study notes: small but important glue for all backend drivers such as pciback and scsiback.
