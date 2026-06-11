# Research: sources/bpf-next/drivers/usb/gadget/legacy/g_ffs.c

Source group: `group-003420-38763599e2b9`
Grouped report: `Docs/researches/groups/group-003420-38763599e2b9_research.md`

## `sources/bpf-next/drivers/usb/gadget/legacy/g_ffs.c`
- Purpose: legacy composite driver for FunctionFS, optionally combined with ECM and/or RNDIS, where registration is deferred until all userspace-provided FunctionFS functions are ready.
- Important symbols/config: module params `bDeviceClass`, `bDeviceSubClass`, `bDeviceProtocol`, `functions[]`; readiness lifecycle via `functionfs_ready_callback()` / `functionfs_closed_callback()`; dynamic per-config arrays `fi_ffs` and `f_ffs`.
- Dependencies/integration: bridges FunctionFS devices (`ffs` instances) with composite gadget registration; optionally adds `"ecm"`, `"geth"`, and `"rndis"` functions into selected configurations.
- Risks: global readiness state (`missing_funcs`, `gfs_registered`) is subtle and assumes callbacks occur under the FunctionFS lock; config assembly mixes userspace-defined interfaces with kernel-defined networking functions and manually repairs `c->interface[]` termination.
- Study notes: this file is mostly orchestration/state management rather than protocol logic; it is one of the more dynamic legacy frontends because userspace supplies part of the gadget definition.
