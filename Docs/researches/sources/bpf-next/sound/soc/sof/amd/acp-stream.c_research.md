# Research: sources/bpf-next/sound/soc/sof/amd/acp-stream.c

Source group: `group-004387-aae7c4141c5b`
Grouped report: `Docs/researches/groups/group-004387-aae7c4141c5b_research.md`

## `sources/bpf-next/sound/soc/sof/amd/acp-stream.c`
- Purpose: ACP stream-slot allocator and stream PTE programming for DMA buffers.
- Important symbols: `acp_dsp_stream_config()`, `acp_dsp_stream_{get,put,init}()`, plus `PTE_GRP{1..8}_OFFSET`.
- Dependencies: SG-buffer address extraction, scratch-memory layout in `struct scratch_reg_conf`, ATU MMIO registers, chip descriptor `sram_pte_offset`.
- Integration role: maps one of eight stream tags to ATU group registers and scratch PTE arrays, stores per-stream `reg_offset` for firmware, and marks stream ownership in `acp_dev_data.stream_buf`.
- Risks/study notes: allocator is simple linear scan with `active` bit only; no locking is visible here, so concurrency safety depends on higher layers.
