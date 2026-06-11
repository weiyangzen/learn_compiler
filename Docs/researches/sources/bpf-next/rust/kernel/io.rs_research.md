# Research: sources/bpf-next/rust/kernel/io.rs

Source group: `group-004164-dae210929a1a`
Grouped report: `Docs/researches/groups/group-004164-dae210929a1a_research.md`

## `sources/bpf-next/rust/kernel/io.rs`
- Purpose: generic I/O abstraction layer for MMIO-like backends, with runtime-checked and compile-time-checked access patterns plus typed register locations.
- Important symbols: `MmioRaw`, `Mmio`, `RelaxedMmio`; `IoCapable<T>`, `IoLoc<T>`, `Io`, `IoKnownSize`; `PhysAddr`, `ResourceSize`.
- Dependencies/integration: wraps kernel MMIO read/write bindings and reexports the register/resource submodules; typed register support is delegated to `io::register`.
- Risks/study notes: `MmioRaw` alone proves nothing about mapping validity; infallible methods require compile-time `SIZE` via `IoKnownSize`; address validation enforces both bounds and alignment through `offset_valid`.
