# Research: sources/bpf-next/drivers/net/ethernet/ti/icssg/icssg_switchdev.h

Source group: `group-002668-e7aa8f12677e`
Grouped report: `Docs/researches/groups/group-002668-e7aa8f12677e_research.md`

## `sources/bpf-next/drivers/net/ethernet/ti/icssg/icssg_switchdev.h`
- Purpose: minimal interface header for switchdev registration helpers and the `prueth_dev_check()` mode predicate.
- Important symbols: `prueth_switchdev_register_notifiers()`, `prueth_switchdev_unregister_notifiers()`, `prueth_dev_check()`.
- Dependencies: includes `icssg_prueth.h`.
- Integration role: keeps switchdev-specific exports isolated from the larger private header surface.
- Risks: none in isolation; it is a thin declaration file.
- Study notes: `prueth_dev_check()` is central to notifier filtering and encodes “ICSSG port + running + switch mode” as the eligibility condition.
