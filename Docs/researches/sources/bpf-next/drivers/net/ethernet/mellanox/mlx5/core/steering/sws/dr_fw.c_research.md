# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_fw.c

Source group: `group-002573-6cb0461dc2ae`
Grouped report: `Docs/researches/groups/group-002573-6cb0461dc2ae_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_fw.c`
- Purpose: builds small firmware-owned flow-table helpers used by SWS, mainly checksum-recalculation tables and multidestination forwarding tables.
- Important symbols: `mlx5dr_fw_create_recalc_cs_ft()` creates a terminating FDB FT with a dummy TTL modify-header action to force checksum recalculation; `mlx5dr_fw_create_md_tbl()` creates a firmware multidest FT and installs one FTE.
- Dependencies: command wrappers for FT/group/FTE/modify-header operations, domain capability data.
- Integration role: device/firmware workaround layer used by action compilation when hardware STE behavior is insufficient.
- Risks: these helpers create real firmware objects that must be torn down in strict reverse order; checksum-recalc FT logic depends on a specific “add zero to TTL” behavior.
- Study notes: `recalc_cs_ft->rx_icm_addr` is cached because action compilation needs the destination ICM address, not just the firmware table id.
