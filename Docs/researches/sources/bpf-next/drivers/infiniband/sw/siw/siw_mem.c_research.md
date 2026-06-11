# Research: sources/bpf-next/drivers/infiniband/sw/siw/siw_mem.c

Source group: `group-002010-9cd0e45cd8ea`
Grouped report: `Docs/researches/groups/group-002010-9cd0e45cd8ea_research.md`

## `sources/bpf-next/drivers/infiniband/sw/siw/siw_mem.c`
- Purpose: memory registration and lookup backend: xarray-based STag lookup, `ib_umem` pinning, PBL allocation/access, memory permission/bounds checks, and WQE memory reference release.
- Important symbols/configuration: `SIW_STAG_MAX_INDEX` defines the 24-bit xarray lookup domain; `siw_mr_add_mem()` allocates and assigns an STag index; `siw_check_mem()` and `siw_check_sge()` enforce PD/permission/bounds checks; `siw_invalidate_stag()` and `siw_mr_drop_mem()` control validity.
- Dependencies/integration: depends on RDMA `ib_umem`, DMA/scatter-gather APIs, and `siw_mem.h`. Called from TX preparation, RX data placement, and verbs MR registration/deregistration.
- Risks: access checking is security-critical. The driver distinguishes full STag equality from index lookup (`stag >> 8`) to catch rekeying. Lifetime is split between xarray presence and `kref`; stale users after invalidation are possible if callers mishandle refs.
- Study notes: follow `siw_check_sge()` into TX/RX call sites to understand how local SGLs become resolved `siw_mem *` references cached inside active WQEs.
