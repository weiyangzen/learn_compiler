# Research: sources/bpf-next/drivers/media/platform/qcom/camss/camss-format.h

Source group: `group-002195-3173680862d9`
Grouped report: `Docs/researches/groups/group-002195-3173680862d9_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/camss/camss-format.h`
- Purpose: common CAMSS format schema, richer than the CSIPHY-local format table.
- Important symbols: `PER_PLANE_DATA(...)` fills per-plane subsampling and BPP metadata; `struct fract` models rational subsampling; `struct camss_format_info` stores media-bus code, bus BPP, memory pixel format, plane count, per-plane subsampling, and per-plane storage BPP.
- Dependencies/integration: consumed by generic format helpers in `camss-format.c` and likely by capture/output blocks that need plane-aware memory layout data.
- Risks/study notes: the schema is expressive enough for multi-plane formats, but callers must interpret `hsub[]`, `vsub[]`, and `bpp[]` consistently; the macro is convenient but expands into designated initializers, so table readability depends on disciplined formatting.
