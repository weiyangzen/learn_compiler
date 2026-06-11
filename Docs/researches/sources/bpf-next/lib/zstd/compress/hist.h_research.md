# Research: sources/bpf-next/lib/zstd/compress/hist.h

Source group: `group-003990-390d31e642d9`
Grouped report: `Docs/researches/groups/group-003990-390d31e642d9_research.md`

## `sources/bpf-next/lib/zstd/compress/hist.h`
- Purpose: public header for histogram counting helpers used by entropy encoders.
- Important symbols/configuration: declares `HIST_count()`, `HIST_count_wksp()`, `HIST_countFast()`, `HIST_countFast_wksp()`, `HIST_count_simple()`, `HIST_add()`, and workspace constants `HIST_WKSP_SIZE_U32` / `HIST_WKSP_SIZE`.
- Dependencies: `zstd_deps.h` for `size_t`.
- Integration role: narrow API layer between generic histogram generation and FSE/HUF compression code.
- Risks: comments explicitly mark several APIs as unsafe if source bytes exceed the max symbol value. The header promises functions (`HIST_count`, `HIST_countFast`) whose implementations are not visible in this prompt, so behavior beyond the documented contract should not be assumed here.
- Study notes: useful as the contract/spec companion to `hist.c`; it makes the safety/performance tradeoffs explicit.
