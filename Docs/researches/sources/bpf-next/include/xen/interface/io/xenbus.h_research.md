# Research: sources/bpf-next/include/xen/interface/io/xenbus.h

Source group: `group-003892-3358877d4ab9`
Grouped report: `Docs/researches/groups/group-003892-3358877d4ab9_research.md`

## `sources/bpf-next/include/xen/interface/io/xenbus.h`
- Purpose: minimal public XenBus state machine definition shared by frontend/backend components.
- Important symbols: `enum xenbus_state` with lifecycle states from `Unknown` through `Connected`, `Closing`, `Closed`, plus reconfiguration states `Reconfiguring` and `Reconfigured`.
- Integration role: higher-level XenBus code uses these numeric states for XenStore-visible synchronization and hotplug sequencing.
- Risks: the enum values are protocol-visible; changing numbering would break peer coordination.
- Study notes: this file is intentionally narrow; combine it with Linux `include/xen/xenbus.h` for driver-side APIs.
