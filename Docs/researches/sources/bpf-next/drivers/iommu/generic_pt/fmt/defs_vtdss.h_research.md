# Research: sources/bpf-next/drivers/iommu/generic_pt/fmt/defs_vtdss.h

Source group: `group-002049-f70832d58518`
Grouped report: `Docs/researches/groups/group-002049-f70832d58518_research.md`

## `sources/bpf-next/drivers/iommu/generic_pt/fmt/defs_vtdss.h`
Purpose: minimal VT-d second-stage type definitions for generic PT compilation. Important symbols are 64-bit `pt_vaddr_t`/`pt_oaddr_t` and `struct vtdss_pt_write_attrs`. Integration role: same templating role as other `defs_*` headers, keeping the main generic code format-neutral. Study note: this format keeps descriptors simple; actual semantics are in `vtdss.h`.
