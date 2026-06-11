# Research: sources/bpf-next/drivers/nvdimm/bus.c

Source group: `group-002930-66481af8ca0f`
Grouped report: `Docs/researches/groups/group-002930-66481af8ca0f_research.md`

## `sources/bpf-next/drivers/nvdimm/bus.c`
- Implements the libnvdimm bus type, device registration lifecycle, ioctl command dispatch for bus and DIMM control nodes, poison-clear accounting, and async probe/unregister orchestration.
- Important symbols include `nvdimm_bus_type`, `nvdimm_bus_register/unregister`, `nd_device_register/unregister`, `__nd_ioctl`, command descriptor tables (`__nd_cmd_{dimm,bus}_descs`), and `nvdimm_clear_poison`. It depends on provider callbacks in `nvdimm_bus_descriptor`, async domains, badrange/badblocks helpers, and user-copy validation.
- Integration role is foundational: every nd device probes through this bus and command ABI. Study notes: ioctl marshalling is table-driven with dynamic field sizing, `ND_CMD_CLEAR_ERROR` is specially gated through namespace occupancy checks, and race control relies on `probe_active`, `ioctl_active`, and the bus reconfiguration mutex rather than per-command serialization alone.
