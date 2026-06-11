# Research: sources/bpf-next/sound/soc/amd/acp/acp-rembrandt.c

Source group: `group-004263-73ece151ad65`
Grouped report: `Docs/researches/groups/group-004263-73ece151ad65_research.md`

## `sources/bpf-next/sound/soc/amd/acp/acp-rembrandt.c`
- Purpose: Rembrandt-specific ACP platform driver and DAI table.
- Important symbols: `acp_rmb_dai[]` defines SP/BT/HS/DMIC DAIs; `acp6x_master_clock_generate()` uses SMN writes/polling to enable SoC MCLK; `rembrandt_audio_probe()` sets `chip->dai_driver`, enables interrupts, and registers the shared ACP platform component.
- Dependencies/integration: sits above `acp_platform_register()` and below the PCI layer; resume uses shared `config_pte_for_stream()`, `config_acp_dma()`, `restore_acp_i2s_params()`, and `restore_acp_pdm_params()`.
- Risks: probe ignores the return value of `acp_platform_register(dev)`; resume replays all live streams under `chip->acp_lock`, so correctness depends on `stream_list` consistency from the shared platform layer.
- Study notes: `chip->rsrc->soc_mclk` gates explicit master-clock generation, which is the main Rembrandt-specific addition versus Renoir.
