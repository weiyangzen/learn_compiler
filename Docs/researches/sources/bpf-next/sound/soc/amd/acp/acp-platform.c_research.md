# Research: sources/bpf-next/sound/soc/amd/acp/acp-platform.c

Source group: `group-004263-73ece151ad65`
Grouped report: `Docs/researches/groups/group-004263-73ece151ad65_research.md`

## `sources/bpf-next/sound/soc/amd/acp/acp-platform.c`
- Purpose: shared PCM/DMA component driver for ACP platform devices.
- Important symbols: hardware capability tables differ for older ACP vs ACP6x/7x; `config_pte_for_stream()` and `config_acp_dma()` program ATU/PTE mappings; `acp_dma_open()/close()` allocate `struct acp_stream` and maintain `chip->stream_list`; `acp_dma_pointer()` reads byte counters from hardware.
- Dependencies/integration: exports `acp_platform_register()` and helper symbols used by per-revision platform drivers and resume callbacks.
- Risks: `acp_platform_unregister()` is a stub, so remove paths depend on devm/component lifetime rather than explicit teardown; `acp_platform_register()` returns status but several callers ignore it; `acp_dma_open()` looks up `chip` via `dev_get_drvdata(dev->parent)`, so parent/child drvdata wiring must stay consistent.
- Study notes: ACP70+ uses different scratch/PTE offsets in `config_acp_dma()`, keyed by `stream->dai_id` and stream direction.
