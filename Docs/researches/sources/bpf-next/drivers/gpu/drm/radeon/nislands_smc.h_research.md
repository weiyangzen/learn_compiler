# Research: sources/bpf-next/drivers/gpu/drm/radeon/nislands_smc.h

Source group: `group-001781-c36c86c4f679`
Grouped report: `Docs/researches/groups/group-001781-c36c86c4f679_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/nislands_smc.h`
- Purpose: packed binary layout definitions for Northern Islands SMC firmware data tables, power states, CAC inputs, memory timing tables, SPLL dividers, and soft-register offsets.
- Important symbols/configuration: `NISLANDS_SMC_SCLK_VALUE` and `NISLANDS_SMC_MCLK_VALUE` mirror hardware clock-control register snapshots; `NISLANDS_SMC_HW_PERFORMANCE_LEVEL` is the core per-level record; `NISLANDS_SMC_STATETABLE` aggregates voltage masks, DPM2 parameters, initial/ACPI/ULV states, driver state, and cached DPM levels; `NI_SMC_SOFT_REGISTER_*` constants define firmware mailbox/register offsets; `SMC_NIslands_MCRegisters`, `SMC_NIslands_MCArbDramTimingRegisters`, and `SMC_NISLANDS_SPLL_DIV_TABLE` describe auxiliary firmware tables.
- Dependencies: uses fixed-width integer types and `#pragma pack(push, 1)` to guarantee byte layout. Register-named fields line up conceptually with hardware definitions from headers like `nid.h`.
- Integration role: host driver code can serialize these structs directly into SMC-accessible memory/firmware blobs. This is the firmware-facing equivalent of a stable wire format.
- Risks: layout is extremely size-sensitive. Packed structs, flexible-array-style members, and firmware header offsets make this fragile across compiler or parser mistakes. `NISLANDS_SMC_SWSTATE` contains `levels[]`, and `NISLANDS_SMC_STATETABLE` embeds that type before later members, which relies on non-trivial layout assumptions.
- Study notes: focus first on `NISLANDS_SMC_HW_PERFORMANCE_LEVEL` and `NISLANDS_SMC_STATETABLE`; those are the key records tying clocks, voltages, throttling, and memory state together.
