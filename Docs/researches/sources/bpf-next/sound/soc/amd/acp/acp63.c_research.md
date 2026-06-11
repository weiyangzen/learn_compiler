# Research: sources/bpf-next/sound/soc/amd/acp/acp63.c

Source group: `group-004263-73ece151ad65`
Grouped report: `Docs/researches/groups/group-004263-73ece151ad65_research.md`

## `sources/bpf-next/sound/soc/amd/acp/acp63.c`
- Purpose: ACP6.3 platform driver and DAI table.
- Important symbols: `acp63_dai[]` adds HS alongside SP/BT/DMIC; `acp63_i2s_master_clock_generate()` programs multiple SMN PLL/DFS registers for 196.6 MHz MCLK; `acp63_audio_probe()` enables interrupts and registers the shared ACP PCM component; `acp63_pcm_resume()` rebuilds DMA/I2S state after suspend.
- Dependencies/integration: same shared platform layer as Renoir/Rembrandt, plus ACP63 revision/resource selection from the PCI side.
- Risks: probe ignores `acp_platform_register(dev)` result; clock-generation sequence is register-heavy and table-free, so any silicon change requires code updates rather than data changes.
- Study notes: ACP63 is the first place where the generic platform layer’s “32 channels / 192 kHz” hardware tables become reachable.
