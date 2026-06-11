# Research: sources/bpf-next/arch/mips/lantiq/xway/dma.c

Source group: `group-000791-96cb93fed864`
Grouped report: `Docs/researches/groups/group-000791-96cb93fed864_research.md`

## `sources/bpf-next/arch/mips/lantiq/xway/dma.c`
Purpose: XWAY DMA engine setup and exported channel-management helpers.

Important symbols/configuration: low-level register helpers/macros; exported APIs `ltq_dma_enable_irq`, `disable_irq`, `ack_irq`, `open`, `close`, `alloc_tx`, `alloc_rx`, `free`, `init_port`; internal `ltq_dma_alloc()` allocates coherent descriptor rings and resets the channel; probe `ltq_dma_init()` powers/reset the engine, disables IRQs, resets all channels, and enables polling.

Dependencies/integration: depends on platform clock lookup, coherent DMA allocation, `struct ltq_dma_channel` / descriptor constants from `<xway_dma.h>`, and OF match `lantiq,dma-xway`.

Risks: spinlock-serialized global MMIO assumes one DMA block; busy wait on `DMA_CHAN_RST`; descriptor allocation failure is not checked in `ltq_dma_alloc()` before programming `CDBA`; channel count comes from hardware ID register.

Study notes: exported helpers are the platform ABI other XWAY drivers likely consume.
