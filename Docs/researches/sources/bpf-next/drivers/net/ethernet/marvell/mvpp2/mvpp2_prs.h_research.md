# Research: sources/bpf-next/drivers/net/ethernet/marvell/mvpp2/mvpp2_prs.h

Source group: `group-002530-c44c38491521`
Grouped report: `Docs/researches/groups/group-002530-c44c38491521_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/mvpp2/mvpp2_prs.h`
- Purpose: defines the parser hardware model used by `mvpp2_prs.c`: TCAM/SRAM sizes, fixed entry IDs, bit offsets, result-info semantics, and public parser APIs.
- Important symbols: `MVPP2_PRS_TCAM_SRAM_SIZE`, `MVPP2_PE_*` reserved entry indices, `MVPP2_PRS_RI_*` result-info bits, `MVPP2_PRS_*_AI_BIT` additional-info bits, and `enum mvpp2_prs_lookup` for lookup stage IDs.
- Dependencies/integration: includes `mvpp2.h` for shared device types; exports `struct mvpp2_prs_entry` and `struct mvpp2_prs_shadow`, which are the ABI between parser rule builders and the device private state.
- Risks: many constants encode hardware ABI directly; changing any offset/mask without matching silicon documentation breaks parsing globally. The reserved ranges for MAC/VLAN filtering also assume a fixed TCAM budget and “3 ports for filter”.
- Study notes: this header is the map for understanding all magic numbers in `mvpp2_prs.c`; the `shadow` struct only tracks `valid/finish/lu/udf/ri`, so anything not mirrored there must be re-read from hardware.
