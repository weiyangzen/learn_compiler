# Research: sources/bpf-next/include/uapi/linux/atmsap.h

Source group: `group-003865-d170ec092894`
Grouped report: `Docs/researches/groups/group-003865-d170ec092894_research.md`

## `sources/bpf-next/include/uapi/linux/atmsap.h`
- Purpose: ATM Service Access Point addressing definitions for low-/high-layer protocol identification.
- Important symbols/configuration: protocol IDs for L2/L3/high-layer/mode fields; terminal/multiplexing codes; `struct atm_blli`, `struct atm_bhli`, `struct atm_sap`; helper `blli_in_use`.
- Dependencies/integration: used inside `atm.h` and `atmsvc.h` for signaling/service description.
- Risks: many protocol-specific subformats are multiplexed in unions; only some fields are valid for specific protocol IDs.
- Study notes: BLLI/BHLI are signaling metadata, not transport data. Understanding the unions is enough for most review tasks.
