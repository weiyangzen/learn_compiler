# Research: sources/bpf-next/drivers/gpu/nova-core/falcon/hal.rs

Source group: `group-001849-1ba715252792`
Grouped report: `Docs/researches/groups/group-001849-1ba715252792_research.md`

## `sources/bpf-next/drivers/gpu/nova-core/falcon/hal.rs`
- Purpose: chipset abstraction trait and factory for Falcon low-level operations.
- Important symbols: `LoadMethod` (`Pio`/`Dma`), trait `FalconHal<E>` with hooks for core selection, signature fuse lookup, BROM programming, RISC-V activity check, reset/scrub wait, and load method; `falcon_hal()` dispatcher over `Chipset`.
- Dependencies: `Chipset`, generic `Falcon<E>`, BAR0.
- Integration role: isolates architecture-specific register semantics from the generic loader in `falcon.rs`.
- Risks: unsupported chipsets return `ENOTSUPP`; all higher layers depend on `Chipset` classification being correct.
- Study notes: the key branch is `< GA102 => PIO`, `GA102+ => DMA`, reflected later in firmware loaders.
