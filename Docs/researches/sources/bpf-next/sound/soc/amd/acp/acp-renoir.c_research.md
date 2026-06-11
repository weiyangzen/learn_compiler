# Research: sources/bpf-next/sound/soc/amd/acp/acp-renoir.c

Source group: `group-004263-73ece151ad65`
Grouped report: `Docs/researches/groups/group-004263-73ece151ad65_research.md`

## `sources/bpf-next/sound/soc/amd/acp/acp-renoir.c`
- Purpose: Renoir-specific ACP platform driver and DAI table.
- Important symbols: `acp_renoir_dai[]` exposes SP, BT, and DMIC only; `renoir_audio_probe()` validates `ACP_RN_PCI_ID`, enables interrupts, and registers the shared PCM component; `rn_pcm_resume()` rebuilds DMA mappings and restores stream parameters after suspend.
- Dependencies/integration: same shared ACP platform/DMA helpers as Rembrandt, but without HS DAI or MCLK generation.
- Risks: probe also ignores `acp_platform_register(dev)` status; remove relies on `acp_platform_unregister()` even though that helper is currently a no-op.
- Study notes: this is the minimal legacy ACP shape in the subset and a useful baseline for comparing newer ACP63/70 additions.
