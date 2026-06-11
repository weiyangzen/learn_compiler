# Research: sources/bpf-next/arch/powerpc/include/asm/floppy.h

Source group: `group-000812-1943efdbb649`
Grouped report: `Docs/researches/groups/group-000812-1943efdbb649_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/floppy.h`
- Purpose: PowerPC-specific glue for the floppy driver, including a software “virtual DMA” fallback and ISA DMA setup.
- Important symbols: register and DMA helper macros `fd_inb`, `fd_outb`, `fd_dma_setup`; `struct fd_dma_ops`; state like `virtual_dma_count`, `doing_vdma`, `fd_ops`; handlers `floppy_hardint()`, `vdma_dma_setup()`, `hard_dma_setup()`, `fd_request_dma()`.
- Dependencies/integration: integrates with generic floppy code via `floppy_interrupt`, ISA DMA API, PCI DMA mapping through `isa_bridge_pcidev`, and platform capability flag `can_use_virtual_dma`.
- Risks/study notes: this header defines substantial static code/data, not just declarations. `hard_dma_setup()` caches the previous DMA mapping and only unmaps on change, so lifetime correctness matters.
