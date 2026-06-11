# Research: sources/bpf-next/drivers/infiniband/hw/bng_re/bng_sp.h

Source group: `group-001972-23625f2ab376`
Grouped report: `Docs/researches/groups/group-001972-23625f2ab376_research.md`

## `sources/bpf-next/drivers/infiniband/hw/bng_re/bng_sp.h`
- Purpose: declares the `bng_re` slow-path device attribute container and the public entrypoint `bng_re_get_dev_attr()`.
- Important symbols: `BNG_VAR_MAX_WQE`, `BNG_VAR_MAX_SGE`, `BNG_RE_NUM_GIDS_SUPPORTED`, `BNG_RE_MAX_OUT_RD_ATOM`, and `struct bng_re_dev_attr`.
- Dependencies: includes `bng_fw.h` for `BNG_MAX_TQM_ALLOC_REQ` and FW-facing types used indirectly by the implementation.
- Integration role: this header defines the capability contract populated by `bng_sp.c` and consumed later by verbs/resource-management code.
- Risks: field set is partly FW-derived and partly software policy-derived; `max_mrw` and `l2_db_size` appear declared here but are not populated in the visible `bng_sp.c` snippet.
- Study notes: the struct is deliberately close to RDMA device-limit concepts: QP/CQ/MR/SRQ capacities, inline data, GIDs, atomic support, and firmware version.
