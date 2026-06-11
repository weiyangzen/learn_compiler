# Research: sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_psfp.c

Source group: `group-002594-7a376fdc1e62`
Grouped report: `Docs/researches/groups/group-002594-7a376fdc1e62_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_psfp.c`
- Purpose: PSFP resource management and hardware programming for stream filters, stream gates, and flow meters.
- Important symbols: static pools `sparx5_psfp_{fm,sg,sf}_pool`; `sparx5_psfp_sg_add/del()`, `sparx5_psfp_sf_add/del()`, `sparx5_psfp_fm_add/del()`; `sparx5_isdx_conf_set()` binds ISDX to SFID/FMID; `sparx5_psfp_sg_config_change()` triggers admin-to-oper synchronization.
- Dependencies: pool helpers, policer/SDLB code, time calculation from `sparx5_new_base_time()`, and TSN/ISDX-related ANA registers.
- Integration role: used by TC flower PSFP actions (`FLOW_ACTION_GATE`, `FLOW_ACTION_POLICE`) to allocate shared hardware objects and stitch them into classification via ISDX.
- Risks: pools are file-static globals, so their lifecycle is shared across all driver instances in this translation unit; SG/FM reuse is index-based and reference-counted, so delete ordering matters; SG config-change wait only logs timeout with `pr_debug`.
- Study notes: `sparx5_psfp_ipv_to_ips()` encodes internal priority selector by setting bit 3 when `ipv > 0`; gate entry intervals are programmed cumulatively because hardware expects cumulative time.
