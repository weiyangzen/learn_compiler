# Research: sources/bpf-next/include/dt-bindings/net/mscc-phy-vsc8531.h

Source group: `group-003733-d4710d24bb45`
Grouped report: `Docs/researches/groups/group-003733-d4710d24bb45_research.md`

## `sources/bpf-next/include/dt-bindings/net/mscc-phy-vsc8531.h`
Purpose: LED mode constants for Microsemi/Microchip VSC8531-class PHYs. Important symbols: `VSC8531_*` LED modes plus VSC8584-specific additions such as `VSC8584_LINK_100FX_1000X_ACTIVITY`. Dependencies/integration: used by PHY DT bindings to map LED functions to the device’s hardware encodings. Risks/study notes: the header mixes VSC8531 and VSC8584 namespaces because they share most encodings; consumers must know which device-specific modes are actually supported.
