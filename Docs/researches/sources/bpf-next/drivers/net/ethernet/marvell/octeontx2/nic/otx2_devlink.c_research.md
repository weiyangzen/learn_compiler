# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/otx2_devlink.c

Source group: `group-002541-5e177e8d914e`
Grouped report: `Docs/researches/groups/group-002541-5e177e8d914e_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/otx2_devlink.c`
- Exposes driver runtime knobs through devlink and, when enabled, manages devlink eswitch mode for representor-capable devices.
- Important symbols: devlink params `mcam_count` and `unicast_filter_count`; validators `otx2_dl_mcam_count_validate()` / `otx2_dl_ucast_flt_cnt_validate()`; registration via `otx2_register_dl()`.
- Dependencies: devlink core, `struct otx2_flow_config`, MCAM flow init/allocation helpers, and representor APIs under `CONFIG_RVU_ESWITCH`.
- Integration role: gives user space a supported path to resize ntuple MCAM allocation and unicast filter count without directly touching ethtool flow programming.
- Risks: `otx2_dl_mcam_count_set()` ignores the return value/partial-allocation behavior of `otx2_alloc_mcam_entries()`, so user-visible state can drift from requested state. `unicast_filter_count` reinitializes MCAM defaults by deleting and rebuilding flows, which is disruptive even though active-rule validation blocks the common unsafe case.
- Study notes: eswitch mode is PF-only and gated by `otx2_rep_dev(pfvf->pdev)`; mode transitions directly call `rvu_rep_create()` / `rvu_rep_destroy()`.
