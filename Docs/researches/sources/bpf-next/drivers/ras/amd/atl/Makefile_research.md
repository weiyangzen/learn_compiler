# Research: sources/bpf-next/drivers/ras/amd/atl/Makefile

Source group: `group-003119-eb81e2af99aa`
Grouped report: `Docs/researches/groups/group-003119-eb81e2af99aa_research.md`

## `sources/bpf-next/drivers/ras/amd/atl/Makefile`
- Purpose: build recipe for the ATL library.
- Important symbols/configuration: aggregates `access.o`, `core.o`, `dehash.o`, `denormalize.o`, `map.o`, `system.o`, `umc.o`, plus optional `prm.o`, into composite object `amd_atl.o`.
- Dependencies: `prm.o` is conditioned on `CONFIG_AMD_ATL_PRM`; final library is emitted by `obj-$(CONFIG_AMD_ATL)`.
- Integration role: shows the library is intentionally decomposed into access/system-discovery/address-transform stages.
- Risks: none visible.
- Study notes: this file is the roadmap for the ATL subsystem’s internal layering.
