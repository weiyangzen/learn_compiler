# Research: sources/bpf-next/drivers/usb/musb/ux500_dma.c

Source group: `group-003448-064503fa2656`
Grouped report: `Docs/researches/groups/group-003448-064503fa2656_research.md`

## `sources/bpf-next/drivers/usb/musb/ux500_dma.c`
- Purpose: DMAEngine-backed DMA controller implementation for UX500 MUSB endpoints.
- Important symbols: `struct ux500_dma_channel`, `struct ux500_dma_controller`, `ux500_dma_controller_create/destroy`, channel allocate/release/program/abort helpers, `ux500_dma_callback`.
- Dependencies/configuration: uses platform data type `struct ux500_musb_board_data`, DMAEngine APIs, `musb_core.h`, and hardcoded endpoint-to-channel naming tables (`iep_*`, `oep_*`).
- Integration role: supplies `struct dma_controller` methods to MUSB core. Each endpoint maps to one of eight TX and eight RX DMA slots, with allocation based on endpoint number pairing (1/9, 2/10, etc.).
- Risks: compatibility is strict (`maxpacket`, buffer alignment, length >= 512, length multiple of 4). The callback only marks full programmed length as completed; no partial accounting is shown. `dmaengine_terminate_all()` is used in abort paths. Allocation hardcodes channel topology.
- Study notes: the fixed endpoint-to-DMA-channel mapping is the most UX500-specific part. Read `ux500_dma_is_compatible()` early; it explains which transfers can bypass PIO.
