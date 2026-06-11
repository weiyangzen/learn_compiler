# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_tlb_inval_job.h

Source group: `group-001843-4c0949228340`
Grouped report: `Docs/researches/groups/group-001843-4c0949228340_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_tlb_inval_job.h`
- Purpose: Public TLB invalidation job API.
- Important symbols/config: Declares create, PRL attach, dependency allocation, push, and ref helpers.
- Dependencies/integration/risk/study: Consumed by code that wants scheduled, dependency-aware invalidations rather than immediate frontend calls. Read with `.c` for ordering/ownership expectations.
