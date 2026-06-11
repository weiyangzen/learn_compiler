# Research: sources/bpf-next/drivers/infiniband/hw/mthca/mthca_profile.c

Source group: `group-002003-ea9d4fa4ae75`
Grouped report: `Docs/researches/groups/group-002003-ea9d4fa4ae75_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mthca/mthca_profile.c`
- Purpose: computes HCA context-memory layout/profile from requested object counts and device limits, then fills `dev->limits` and `init_hca` base/size fields.
- Important symbols: resource enum `MTHCA_RES_*`, fixed defaults `MTHCA_NUM_EQS` and `MTHCA_NUM_PDS`, and `mthca_make_profile()` which sizes, sorts, packs, bounds-checks, and commits resources.
- Dependencies: `mthca_is_memfree(dev)` to choose Arbel ICM vs Tavor DDR address space; `dev_lim` entry sizes; `mthca_init_hca_param` output structure.
- Integration role: central configuration step before table initializers, determining counts/bases for QP/CQ/MPT/MTT/MCG/UAR/UARC and derived fields like `rdb_shift`.
- Risks: packing assumes power-of-two sizes and aligns only by sorted-size ordering; incorrect request values can overflow available context memory and abort init. `mc_hash_sz` depends on `profile[i].log_num - 1`, so zero/undersized MCG requests would be sensitive.
- Study notes: the function also decides FMR reservation policy, disabling reserved Tavor FMR MTTs on memfree or 64-bit builds and disabling Sinai key optimization if MPT table exceeds 2^23 entries.
