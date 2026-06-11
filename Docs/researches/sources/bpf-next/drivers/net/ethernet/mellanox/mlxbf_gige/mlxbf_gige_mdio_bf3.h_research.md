# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxbf_gige/mlxbf_gige_mdio_bf3.h

Source group: `group-002576-e0bcd14e3b7a`
Grouped report: `Docs/researches/groups/group-002576-e0bcd14e3b7a_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxbf_gige/mlxbf_gige_mdio_bf3.h`
Purpose: BF3-specific MDIO gateway/config register definitions. Important symbols: different offsets from BF2, split read-data register, BF3 field masks/shifts. Integration role: BF3 half of the MDIO generation abstraction. Study note: BF3 separates read data from the GW register and has different config register partitioning, so reuse with BF2 assumptions would be incorrect.
