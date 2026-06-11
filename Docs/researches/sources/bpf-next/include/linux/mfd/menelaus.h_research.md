# Research: sources/bpf-next/include/linux/mfd/menelaus.h

Source group: `group-003777-ce305b348a80`
Grouped report: `Docs/researches/groups/group-003777-ce305b348a80_research.md`

## `sources/bpf-next/include/linux/mfd/menelaus.h`
- Purpose: public control API for the Menelaus power-management chip, focused on MMC slot/power and regulator controls.
- Important symbols: `struct menelaus_platform_data` with `late_init`, MMC callback registration, slot/open-drain helpers, voltage-setting functions, slot-pin query, and sleep-enable bit masks like `EN_VPLL_SLEEP`.
- Dependencies/integration: minimal forward declarations only; this is an exported functional API, not a register map header.
- Risks: interface is old-style global function API with no explicit device handle, which implies singleton/global state and limits composability.
- Study notes: the header exposes operations at policy level, not raw register level; useful when identifying legacy board code dependencies.
