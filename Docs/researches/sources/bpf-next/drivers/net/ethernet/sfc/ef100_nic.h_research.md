# Research: sources/bpf-next/drivers/net/ethernet/sfc/ef100_nic.h

Source group: `group-002636-797f109a21f4`
Grouped report: `Docs/researches/groups/group-002636-797f109a21f4_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/ef100_nic.h`
- Purpose: shared EF100 NIC declarations, stats enum, capability helper, and per-device private state.
- Important symbols/configuration: `struct ef100_nic_data` stores MCDI buffer, three capability words, warm boot count, event-queue phase bitmap, stats array, MAE/mport state, privilege flag `grp_mae`, and TSO design-parameter limits; `EF100_STAT_*` enumerates exposed hardware/software counters; `efx_ef100_has_cap()` tests capability bits using `MC_CMD_GET_CAPABILITIES_V4_OUT_*_LBN`.
- Dependencies: shared `net_driver.h`, `nic_common.h`, and MAC/client-handle helpers declared here but implemented in `ef100_nic.c`.
- Integration role: this header is the common contract for EF100 codepaths that need private NIC state or exported helpers.
- Risks: the capability macro is tied to V4 bit naming even though EF100 stores V2/V3 capability words separately; callers must pass the correct capability word explicitly.
- Study notes: `struct ef100_nic_data` is the compact summary of what EF100-specific runtime state exists across the driver.
