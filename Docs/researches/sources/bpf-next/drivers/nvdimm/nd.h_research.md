# Research: sources/bpf-next/drivers/nvdimm/nd.h

Source group: `group-002930-66481af8ca0f`
Grouped report: `Docs/researches/groups/group-002930-66481af8ca0f_research.md`

## `sources/bpf-next/drivers/nvdimm/nd.h`
- Main internal subsystem header: defines core data structures (`nvdimm_drvdata`, `nd_mapping`, `nd_region`, `nd_btt`, `nd_pfn`, `nd_dax`), label field accessors, claim/personality enums, and many inline helpers used across the directory.
- Important symbols include `ND_MAX_LANES`, `INT_LBASIZE_ALIGNMENT`, `NVDIMM_IO_ATOMIC`, the large family of `nsl_get_*` / `nsl_set_*` helpers for EFI/CXL label abstraction, `nd_inc_seq()`, and the `DEFINE_GUARD(nvdimm_bus, ...)` lock wrapper. This header concentrates ABI-adjacent interpretation logic even though it is not itself on-media.
- Integration role is the shared semantic layer for all files here. Study notes: it normalizes EFI vs CXL label formats behind accessors, embeds feature-guarded stubs for BTT/PFN/DAX/claim support, and encodes several subtle invariants such as badblock checks being sector-based and BTT sequence cycling through `01,10,11`.
