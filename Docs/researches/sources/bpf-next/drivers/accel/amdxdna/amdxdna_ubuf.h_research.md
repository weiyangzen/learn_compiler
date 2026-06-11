# Research: sources/bpf-next/drivers/accel/amdxdna/amdxdna_ubuf.h

Source group: `group-000977-057a1d9d1ad2`
Grouped report: `Docs/researches/groups/group-000977-057a1d9d1ad2_research.md`

## `sources/bpf-next/drivers/accel/amdxdna/amdxdna_ubuf.h`
- Purpose: declaration for user-buffer dma-buf creation helper.
- Key symbols/config: `amdxdna_get_ubuf()`.
- Dependencies/integration: consumed by GEM BO creation path only in this subset.
- Risks/study notes: header is intentionally thin; behavior is entirely in `amdxdna_ubuf.c`.
