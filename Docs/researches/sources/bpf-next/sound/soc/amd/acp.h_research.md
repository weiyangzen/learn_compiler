# Research: sources/bpf-next/sound/soc/amd/acp.h

Source group: `group-004262-cbd41ee04f0f`
Grouped report: `Docs/researches/groups/group-004262-cbd41ee04f0f_research.md`

## `sources/bpf-next/sound/soc/amd/acp.h`
Purpose: shared constants, register-derived offsets, descriptor indices, and private structs for the older AMD ACP DMA driver path.

- Important symbols: PTE offsets, SRAM bank addresses, DMA channel numbers, descriptor index assignments, I2S instance IDs, destination encodings, `struct audio_substream_data`, `struct audio_drv_data`, `struct acp_platform_info`, and `acp_dma_dscr_transfer_t`.
- Integration role: `acp-pcm-dma.c` and machine drivers use this as the contract for passing stream-routing metadata and programming ACP DMA.
- ABI relevance: descriptor layout and buffer/window offsets are hardware-facing; `struct acp_platform_info` is the machine-to-platform handoff object.
- Risks: hard-coded descriptor numbering and bank allocation encode strong assumptions about concurrent stream layout; some constants are ASIC-specific and guarded only in caller logic.
- Study notes: treat this as the map needed to decode `acp-pcm-dma.c`; without it the routing logic is opaque.
