# Research: sources/bpf-next/arch/parisc/include/asm/dma.h

Source group: `group-000801-fa8eacded044`
Grouped report: `Docs/researches/groups/group-000801-fa8eacded044_research.md`

## `sources/bpf-next/arch/parisc/include/asm/dma.h`
Legacy ISA-style DMA definitions and compatibility stubs. It exports constants, residue computation, enable/disable paths gated by `CONFIG_SUPERIO`, and many no-op setters so legacy drivers compile; the main risk is that much of this interface is effectively nonfunctional on modern PA systems.
