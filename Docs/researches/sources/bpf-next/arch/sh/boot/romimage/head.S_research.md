# Research: sources/bpf-next/arch/sh/boot/romimage/head.S

Source group: `group-000877-828b03d283a4`
Grouped report: `Docs/researches/groups/group-000877-828b03d283a4_research.md`

## `sources/bpf-next/arch/sh/boot/romimage/head.S`
Purpose: early `romImage` entry code that runs board-specific ROM setup, optionally self-loads via MMCIF, copies zero-page data to `_text`, then jumps into appended `zImage`. Key symbols: `romstart`, `empty_zero_page_dst`, `extra_data_size`, optional `mmcif_loader`. Dependencies/integration: includes `<mach/romimage.h>` for board setup and coordinates layout with `romimage/Makefile`. Risks/study notes: data layout is position-sensitive; the MMCIF path adjusts by `PAGE_SIZE` and computed offsets rather than reloc tables.
