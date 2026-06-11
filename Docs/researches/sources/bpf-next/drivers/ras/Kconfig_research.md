# Research: sources/bpf-next/drivers/ras/Kconfig

Source group: `group-003119-eb81e2af99aa`
Grouped report: `Docs/researches/groups/group-003119-eb81e2af99aa_research.md`

## `sources/bpf-next/drivers/ras/Kconfig`
- Purpose: top-level Kconfig menu for RAS features in this subset.
- Important symbols/configuration: `menuconfig RAS` gates the tree; it sources `arch/x86/ras/Kconfig` and `drivers/ras/amd/atl/Kconfig`; `RAS_FMPM` is a tristate FRU Memory Poison Manager depending on `AMD_ATL && ACPI_APEI`.
- Dependencies: ties generic RAS enablement to the AMD ATL library by dependency and subordinate includes.
- Integration role: ATL becomes a reusable lower layer for FMPM and likely other x86 RAS flows.
- Risks: build/config only; no runtime logic.
- Study notes: useful for seeing ATL’s intended consumers and that ATL is not a standalone feature toggle outside `RAS`.
