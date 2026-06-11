# Research: sources/bpf-next/arch/s390/boot/uv.h

Source group: `group-000863-f43c2e81d8e3`
Grouped report: `Docs/researches/groups/group-000863-f43c2e81d8e3_research.md`

## `sources/bpf-next/arch/s390/boot/uv.h`
- Purpose: local header exposing the small UV boot API.
- Important symbols: `adjust_to_uv_max()`, `sanitize_prot_virt_host()`, `uv_query_info()`.
- Dependencies/integration: included by `startup.c`; keeps boot module coupling explicit.
- Risks/study notes: no data declarations here; preserved globals live in `uv.c`.
