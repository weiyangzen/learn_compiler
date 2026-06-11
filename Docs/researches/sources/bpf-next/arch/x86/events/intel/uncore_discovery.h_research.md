# Research: sources/bpf-next/arch/x86/events/intel/uncore_discovery.h

Source group: `group-000910-78a280bc8ebc`
Grouped report: `Docs/researches/groups/group-000910-78a280bc8ebc_research.md`

## `sources/bpf-next/arch/x86/events/intel/uncore_discovery.h`
- Purpose: constants, bit masks, packed discovery-table structures, and prototypes for uncore discovery support.
- Important symbols/config: discovery MSR/device IDs, DVSEC offsets/masks, `GENERIC_PMON_*` masks, `enum uncore_access_type`, `struct uncore_global_discovery`, `struct uncore_unit_discovery`, and RB-tree node structs for discovered types/units.
- Dependencies: consumed by `uncore_discovery.c`, `uncore.c`, and platform files that opt into discovery-backed initialization.
- Integration role: documents the hardware discovery table layout and defines the minimal metadata persisted into runtime RB trees (`pmu_idx`, `id`, `die`, `addr`).
- Risks: structure field widths and bit allocations are hardware ABI; any mismatch breaks discovery parsing. `uncore_discovery_invalid_unit()` is a coarse validity check and may hide partial-table quirks.
- Study notes: use this file as the glossary for `uncore_discovery.c`. `UNCORE_DISCOVERY_PCI_*` extractors explain how PCI-discovered box control addresses are packed.
