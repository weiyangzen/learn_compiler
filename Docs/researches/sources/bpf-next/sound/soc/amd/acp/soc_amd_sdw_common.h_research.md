# Research: sources/bpf-next/sound/soc/amd/acp/soc_amd_sdw_common.h

Source group: `group-004263-73ece151ad65`
Grouped report: `Docs/researches/groups/group-004263-73ece151ad65_research.md`

## `sources/bpf-next/sound/soc/amd/acp/soc_amd_sdw_common.h`
- Purpose: shared constants and small data structures for AMD SoundWire machine drivers.
- Important symbols: ACP63/70 PCI revision aliases, quirk-bit definitions (`ASOC_SDW_ACP_DMIC`, `ASOC_SDW_CODEC_SPKR`), CPU pin IDs, `ACP_DMIC_BE_ID`, and `struct amd_mc_ctx`.
- Dependencies/integration: consumed by both SDW machine drivers and `acp-sdw-mach-common.c`.
- Risks: all routing IDs are hard-coded; any ACP pinmap change requires source edits rather than descriptor changes.
- Study notes: the quirk bits are overloaded into a single `unsigned long`, with `SOC_JACK_JDSRC()` using the low nibble and feature bits above it.
