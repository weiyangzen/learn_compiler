# Research: sources/bpf-next/drivers/misc/ocxl/pasid.c

Source group: `group-002309-a42fa2687a24`
Grouped report: `Docs/researches/groups/group-002309-a42fa2687a24_research.md`

## `sources/bpf-next/drivers/misc/ocxl/pasid.c`
- Purpose: simple range allocator/free list for PASID and ACTAG subranges per function.
- Important symbols: `struct id_range`, `range_alloc()`, `range_free()`, exported `ocxl_pasid_afu_*` and `ocxl_actag_afu_*`.
- Dependencies: linked-list APIs, `ocxl_fn` configuration fields (`max_pasid_log`, `actag_enabled`).
- Integration role: supplies contiguous hardware ID windows to AFUs within a PCI function.
- Risks: list ordering is assumed by `range_alloc()` and maintained via insertion before `pos`; correctness relies on exact-match frees. `max_pasid = 1 << max_pasid_log` looks like an exclusive upper bound but is passed straight as `max_id`, so off-by-one interpretation deserves checking against callers/hardware numbering.
- Study notes: allocator is first-fit over sorted ranges, not IDA/bitmap-based; fragmentation behavior is simple and deterministic.
