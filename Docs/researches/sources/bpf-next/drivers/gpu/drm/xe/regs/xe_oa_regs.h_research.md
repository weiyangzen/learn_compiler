# Research: sources/bpf-next/drivers/gpu/drm/xe/regs/xe_oa_regs.h

Source group: `group-001831-ef78c693cc9f`
Grouped report: `Docs/researches/groups/group-001831-ef78c693cc9f_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/regs/xe_oa_regs.h`
- Purpose: register map for OA/performance streaming units across OAR/OAG/OAC/OAM/OAMERT blocks.
- Important symbols: enable/control/status registers (`OAG_OACONTROL`, `OAG_OASTATUS`, `OAM_CONTROL(base)`), buffer pointers, debug bits, and `GT_NOA_ENABLE`.
- Dependencies: uses `XE_REG`, masked-register option, and external base like `MEDIA_GT_GSI_OFFSET`.
- Integration role: consumed by OA/perf metric collection code to configure counters, report format, buffers, trigger behavior, and media/compute instances.
- Risks: multiple OA units have similar but not identical layouts; mixing `OAG` vs `OAM` semantics is easy. Some macros depend on unavailable external constants.
- Study notes: separate “global enable/noa” from “per-unit control/buffer pointers”; `*_USED_BITS` macros indicate which control bits are intentionally programmed.
