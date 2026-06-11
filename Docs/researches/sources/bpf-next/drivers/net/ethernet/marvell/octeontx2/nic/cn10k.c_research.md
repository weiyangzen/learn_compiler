# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/cn10k.c

Source group: `group-002540-55ac46bf2368`
Grouped report: `Docs/researches/groups/group-002540-55ac46bf2368_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/cn10k.c`
- Purpose: CN10K-specific NIC hardware operations, especially LMTST-based SQ flushing and ingress policer/bandwidth-profile support.
- Important symbols: `otx2_init_hw_ops()` selects legacy vs CN10K ops based on `CN10K_LMTST`; `cn10k_lmtst_init()` allocates per-CPU LMT regions; `cn10k_sq_aq_init()` fills CN10K SQ context fields; `cn10k_sqe_flush()` uses LMTST instead of legacy stores; `cn10k_*ipolicer*()` alloc/free/map/configure ingress policer profiles.
- Dependencies: mailbox alloc/sync helpers, per-CPU allocation, `qmem_alloc`, hardware structs from `otx2_struct.h`, and shared abstractions in `struct dev_hw_ops`.
- Integration role: plugs CN10K-specific behavior under the generic NIC driver. `otx2_common.c` calls through `pfvf->hw_ops`, while TC/policer features rely on the CN10K-only `NIX_AQ_CTYPE_BANDPROF` path.
- Risks: rate/burst programming is integer-approximation code with capped exponents; edge rates are quantized. `cn10k_free_matchall_ipolicer()` continues unmapping even after per-RQ errors. The code assumes `hw.lmt_info` and dynamic LMT memory were initialized before any flush path is used.
- Study notes: the policing path writes `band_prof_id` low bits plus `band_prof_id_h` high bits, matching the extra profile-space support visible in `rvu_struct.h`.
