# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_lag.h

Source group: `group-002500-f03b743402d2`
Grouped report: `Docs/researches/groups/group-002500-f03b743402d2_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_lag.h`
- Purpose: LAG state definitions, constants, and public helper declarations.
- Important symbols: role enum `ice_lag_role`, port/index/bitmap constants, retry/config constants, `struct ice_lag`, `struct ice_lag_netdev_list`, and `struct ice_lag_work`.
- Data model: `struct ice_lag` holds bond topology, active/primary flags, active-active bookkeeping (`q_home`, `sec_vf`, `port_bitmap`), switch recipe IDs, and installed rule IDs.
- Integration role: shared interface for init/rebuild/reset/failover helpers used elsewhere in the driver.
- Risks/study notes: `struct ice_lag` is dense and encodes both policy state and hardware resource IDs; it is the map for understanding `ice_lag.c`.
