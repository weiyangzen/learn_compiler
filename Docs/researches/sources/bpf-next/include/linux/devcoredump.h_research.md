# Research: sources/bpf-next/include/linux/devcoredump.h

Source group: `group-003752-be80242591e1`
Grouped report: `Docs/researches/groups/group-003752-be80242591e1_research.md`

## `sources/bpf-next/include/linux/devcoredump.h`
- Purpose: device coredump framework API for exposing crash data via sysfs/uevents.
- Important symbols/config: timeout constant `DEVCD_TIMEOUT`; scatterlist cleanup helper `_devcd_free_sgtable`; dump creation APIs `dev_coredumpv`, `dev_coredumpm_timeout`, `dev_coredumpsg`, `dev_coredumpm`; lifecycle helper `dev_coredump_put`.
- Dependencies/integration: tied to device model, modules, vmalloc/slab, scatterlists, and userspace retrieval through the devcoredump framework.
- Risks/study notes: disabled-config stubs free or discard the supplied data immediately, so callers must not assume persistence after calling. `_devcd_free_sgtable()` assumes any chained SG tables are freed exactly once from the first table head.
