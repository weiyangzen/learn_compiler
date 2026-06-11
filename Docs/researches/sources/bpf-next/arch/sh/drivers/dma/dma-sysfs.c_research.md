# Research: sources/bpf-next/arch/sh/drivers/dma/dma-sysfs.c

Source group: `group-000877-828b03d283a4`
Grouped report: `Docs/researches/groups/group-000877-828b03d283a4_research.md`

## `sources/bpf-next/arch/sh/drivers/dma/dma-sysfs.c`
Purpose: sysfs exposure for the SH DMA API and per-channel configuration. Key symbols: custom `dma` bus, root `devices` attribute, per-channel `dev_id`, `config`, `mode`, `count`, `flags`, and `dma_create_sysfs_files()`. Dependencies/integration: relies on `to_dma_channel()` and `struct dma_channel.dev` embedding from the DMA core. Risks/study notes: top-level `devices` loop only scans channels `0..15`, which can under-report larger virtual-channel spaces; `dma_store_dev_id()` uses raw `strcpy()` from sysfs input.
