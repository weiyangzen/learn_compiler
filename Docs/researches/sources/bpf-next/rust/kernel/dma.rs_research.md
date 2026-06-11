# Research: sources/bpf-next/rust/kernel/dma.rs

Source group: `group-004163-ecaca76c4d3c`
Grouped report: `Docs/researches/groups/group-004163-ecaca76c4d3c_research.md`

## `sources/bpf-next/rust/kernel/dma.rs`
- Purpose: DMA abstraction layer covering device DMA capability setup, coherent allocations (`Coherent`, `CoherentBox`, `CoherentHandle`), DMA attributes/directions, DebugFS binary export, and field-level access macros.
- Important symbols/config: `dma::Device` trait extends bus devices in `Core` context with `dma_set_*` helpers; `DmaMask` gives compile-time or fallible bitmask construction; `Attrs` wraps DMA attribute flags; `Coherent<T>` owns mapped coherent memory and DMA address, `CoherentBox<T>` adds safe CPU-only mutable initialization before exposing DMA handle, `CoherentHandle` allocates with `DMA_ATTR_NO_KERNEL_MAPPING`.
- Dependencies: `device::{Bound, Core}`, raw DMA mapping bindings, `KnownSize`, `AsBytes`/`FromBytes`, `debugfs::BinaryWriter`, `UserSliceWriter`.
- Integration role: central Rust-side DMA memory API for drivers, with direct ties to `Device<Bound>` lifetime guarantees and optional DebugFS dumping via binary reads.
- Risks/study notes: comments explicitly flag an unresolved soundness/lifecycle issue that DMA allocations may outlive device resources because they are not yet embedded in `Devres`; safe `Deref/DerefMut` on `CoherentBox` are only sound before conversion to `Coherent`; `dma_read!`/`dma_write!` intentionally use volatile access as a kernel-style escape hatch for hardware races, not general Rust data-race safety.
