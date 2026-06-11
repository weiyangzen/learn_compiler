# Research: sources/bpf-next/include/xen/platform_pci.h

Source group: `group-003892-3358877d4ab9`
Grouped report: `Docs/researches/groups/group-003892-3358877d4ab9_research.md`

## `sources/bpf-next/include/xen/platform_pci.h`
- Purpose: constants and helpers for Xen PV-on-HVM platform PCI I/O port protocol and unplug policy.
- Important symbols: `XEN_IOPORT_*` offsets, unplug flags `XEN_UNPLUG_*`, helper predicates `xen_must_unplug_nics()`, `xen_must_unplug_disks()`, and PV-device presence helpers.
- Dependencies/integration: configuration-sensitive; some helpers are real externs under `CONFIG_XEN_PVHVM`, otherwise compile-time fallbacks based on `CONFIG_XEN`.
- Risks: I/O port offsets intentionally alias based on access width, so misuse of width would hit different semantics. Device-presence helpers vary sharply by config.
- Study notes: read as boot/platform negotiation glue rather than generic PCI API.
