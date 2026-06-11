# Research: sources/bpf-next/sound/soc/rockchip/rockchip_i2s.h

Source group: `group-004381-d56ed836ea77`
Grouped report: `Docs/researches/groups/group-004381-d56ed836ea77_research.md`

## `sources/bpf-next/sound/soc/rockchip/rockchip_i2s.h`
- Purpose: Register and bitfield definitions for the Rockchip I2S controller used by both controller and machine drivers.
- Important symbols: Encodes `TXCR`, `RXCR`, `CKR`, `DMACR`, interrupt, transfer, clear, channel-count, and IO-direction fields, plus register offsets like `I2S_TXCR`, `I2S_RXDR`.
- Dependencies/integration: Consumed directly by `rockchip_i2s.c` and included by several machine drivers for shared constants.
- Study notes: Macro naming reflects transmit/receive symmetry; `I2S_IO_*` encodings are ABI-critical for GRF writes and differ from the TDM header’s values.
