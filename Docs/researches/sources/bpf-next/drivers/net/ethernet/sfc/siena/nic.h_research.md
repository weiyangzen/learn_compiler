# Research: sources/bpf-next/drivers/net/ethernet/sfc/siena/nic.h

Source group: `group-002647-2daa79931935`
Grouped report: `Docs/researches/groups/group-002647-2daa79931935_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/siena/nic.h`
- Purpose: Siena/Falcon-specific declarations layered above generic NIC infrastructure.
- Important symbols: PHY type enum (`PHY_TYPE_*`), Siena MAC stat enum (`SIENA_STAT_*`), `struct siena_nic_data`, and prototypes for farch TX/RX/event/filter/interrupt/global-resource helpers.
- Dependencies: `nic_common.h` and `efx.h`.
- Integration role: provides Siena-specific state and function declarations consumed by other driver files and by the `efx_nic_type` implementation elsewhere.
- Risks: stat enum order is part of the implicit stats layout contract; PHY type constants are used in diagnostic branching such as SFT9001 cable tests.
- Study notes: use this header as the Siena-specific companion to `net_driver.h`/`nic_common.h`.
