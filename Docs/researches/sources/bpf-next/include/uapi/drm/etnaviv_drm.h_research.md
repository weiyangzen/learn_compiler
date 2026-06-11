# Research: sources/bpf-next/include/uapi/drm/etnaviv_drm.h

Source group: `group-003862-cf87ed4f95d5`
Grouped report: `Docs/researches/groups/group-003862-cf87ed4f95d5_research.md`

## `sources/bpf-next/include/uapi/drm/etnaviv_drm.h`

- Purpose: Etnaviv GPU UAPI for querying hardware parameters, GEM buffer management, CPU synchronization, command submission/relocation, fences, userptr import, BO waits, and performance-monitor discovery.
- Important symbols: `drm_etnaviv_timespec` for 32/64-safe absolute timeouts; `ETNAVIV_PARAM_*` hardware query IDs; BO flags (`ETNA_BO_*`), CPU prep flags (`ETNA_PREP_*`), submit flags (`ETNA_SUBMIT_*`), wait flags (`ETNA_WAIT_*`), and ioctl payload structs like `drm_etnaviv_gem_submit`.
- Dependencies/integration: includes `drm.h`; ioctl ABI follows DRM command numbering; submit path ties together BO table, reloc table, command stream bytes, optional perf monitor requests, and optional fence FDs.
- Integration role: exposes a low-level GPU submission contract where userspace owns relocation ordering, presumed addresses, and optional softpin address management.
- Risks: reloc entries must be sorted by `submit_offset`; softpin shifts GPU VA management burden to userspace; many fields are in/out and reuse meaning across paths; timeout structs are absolute monotonic times.
- Study notes: the header’s initial compatibility rules are important: no raw pointers, keep alignment stable, and only append zero-compatible fields. That note is effectively part of the ABI contract.
