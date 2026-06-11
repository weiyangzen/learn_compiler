# Research: sources/bpf-next/sound/soc/renesas/siu.h

Source group: `group-004381-d56ed836ea77`
Grouped report: `Docs/researches/groups/group-004381-d56ed836ea77_research.md`

## `sources/bpf-next/sound/soc/renesas/siu.h`
- Purpose: Shared firmware/layout/API header for Renesas SH7343/SH7722 SIU driver stack, usable by kernel code and firmware-building userspace.
- Important symbols: Memory layout constants for PRAM/XRAM/YRAM, `struct siu_spb_param`, `struct siu_firmware`, kernel-only `struct siu_info`, `struct siu_stream`, `struct siu_port`.
- Dependencies/integration: Kernel section pulls in dmaengine, SuperH DMA (`sh_dma.h`), interrupt/MMIO, and ALSA headers; exports `siu_component`, `siu_i2s_data`, `siu_ports`, `siu_init_port()`, `siu_free_port()`.
- Register model: Defines SIU register indices as `u32` offsets for raw MMIO access via `siu_write32()/siu_read32()`.
- Risks/study notes: Global state (`siu_i2s_data`, `siu_ports`) means the implementation is not naturally multi-instance-safe; firmware struct layout is ABI-relevant because `siu_dai.c` memcpy-loads binary firmware directly into this shape.
