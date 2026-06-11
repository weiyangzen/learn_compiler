# Research: sources/bpf-next/drivers/net/ethernet/sfc/nic_common.h

Source group: `group-002643-55f4e3b91be3`
Grouped report: `Docs/researches/groups/group-002643-55f4e3b91be3_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/nic_common.h`
- Purpose: common low-level NIC helpers and wrappers around the `efx_nic_type` operations.
- Important symbols/configuration: revision enum (`EFX_REV_HUNT_A0`, `EFX_REV_EF100`, `EFX_REV_X4`), event-presence detection using “all ones” cleared entries, queue descriptor accessors, TX empty/push heuristics, stats helper APIs, and interrupt/buffer function declarations.
- Integration/risk/study: this is the inline glue between generic callers and hardware ops. The most ABI-sensitive logic is the event validity rule and TX empty detection via `empty_read_count`; incorrect assumptions here would break datapath synchronisation.
