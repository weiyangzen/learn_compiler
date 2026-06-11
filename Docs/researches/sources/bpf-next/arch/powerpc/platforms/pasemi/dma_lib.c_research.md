# Research: sources/bpf-next/arch/powerpc/platforms/pasemi/dma_lib.c

Source group: `group-000844-a25e11f9a629`
Grouped report: `Docs/researches/groups/group-000844-a25e11f9a629_research.md`

## `sources/bpf-next/arch/powerpc/platforms/pasemi/dma_lib.c`
Purpose: shared DMA-engine utility library for PA Semi SoCs, handling channel/ring/flag/function allocation and MMIO access.

Important symbols/configuration: exported register accessors (`pasemi_read/write_*_reg`), channel alloc/free (`pasemi_dma_alloc_chan/free_chan`), ring/buffer allocators, start/stop helpers, flag/function allocation, and one-time `pasemi_dma_init()` which finds PCI devices, maps IOB/MAC/DMA resources, initializes channel bitmaps, and enables TX/RX sections.

Dependencies: PA Semi PCI device IDs, OF mapping fallbacks, coherent DMA API, IRQ mapping, bitmap helpers, `asm/pasemi_dma.h`, `machine_is(pasemi)`.

Integration role: platform-internal service layer likely used by network/storage drivers needing PA Semi DMA hardware.

Risks: several boundary bugs are visible in this file alone. `pasemi_alloc_rx_chan()` compares against `MAX_TXCH` instead of `MAX_RXCH`; `pasemi_dma_free_buf()` passes `handle` as CPU address to `dma_free_coherent()` instead of the original buffer pointer; `pasemi_dma_alloc_fun()/free_fun()` use `MAX_FLAGS` bounds instead of `MAX_FUN`. Init locking uses `spin_lock()` around operations that can sleep (`pci_get_device`, `ioremap`, `cond_resched` elsewhere not in lock, but allocation/map calls here), which is suspicious.

Study notes: track resource lifetime carefully. `map_onedev()` demonstrates firmware fallback mapping based on `devfn`, another sign of legacy firmware accommodation.
