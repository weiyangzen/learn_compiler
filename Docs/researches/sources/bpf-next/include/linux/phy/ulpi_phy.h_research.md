# Research: sources/bpf-next/include/linux/phy/ulpi_phy.h

Source group: `group-003798-74f91a17cb5f`
Grouped report: `Docs/researches/groups/group-003798-74f91a17cb5f_research.md`

## `sources/bpf-next/include/linux/phy/ulpi_phy.h`
- Purpose: inline helper for creating/destroying a generic PHY instance for a ULPI device.
- Important symbols/config: `ulpi_phy_create()` and `ulpi_phy_destroy()`.
- Dependencies/integration: uses generic PHY framework plus ULPI device hierarchy; automatically registers a lookup named `"usb2-phy"` against the ULPI parent’s device name.
- Risks/study notes: creation is two-step and rollback-aware; failures after `phy_create()` explicitly destroy the partially created PHY. The lookup naming convention is part of the binding contract.
