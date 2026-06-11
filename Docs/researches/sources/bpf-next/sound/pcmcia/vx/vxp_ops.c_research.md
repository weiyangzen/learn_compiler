# Research: sources/bpf-next/sound/pcmcia/vx/vxp_ops.c

Source group: `group-004261-f7c084300ef7`
Grouped report: `Docs/researches/groups/group-004261-f7c084300ef7_research.md`

## `sources/bpf-next/sound/pcmcia/vx/vxp_ops.c`
- Purpose: low-level register, firmware-loading, pseudo-DMA, codec, clock/input-source, and IRQ-ack support for VXpocket hardware.
- Important symbols: `vxp_reg_offset[]` maps VX core register IDs to PCMCIA offsets; `vxp_load_dsp()` handles four firmware stages; `vxp_test_and_ack()` acknowledges memory IRQ via `DIALOG`; `vxp_dma_write/read()` implement pseudo-DMA over the card FIFO.
- Dependencies: shared VX core helpers (`vx_check_isr`, `snd_vx_load_boot_image`, `snd_vx_dsp_boot/load`, IRQ helpers), firmware API, and register bits from `vxpocket.h`.
- Integration role: exports `snd_vxpocket_ops`, the hardware-operations table consumed by `snd_vx_create()` in `vxpocket.c`.
- Risks: firmware download is handshake-heavy and only weakly validates data (mismatches log but do not abort immediately). Pseudo-DMA logic assumes aligned sizes and manual wrap handling. `regCDSP`/`regDIALOG` are software shadows that must stay authoritative.
- Study notes: mic handling differs materially by hardware type. `vxp_change_audio_source()` and `vxp_set_clock_source()` are the main policy hooks the generic VX layer will call during stream/control changes.
