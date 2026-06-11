# Research: sources/bpf-next/rust/kernel/io/mem.rs

Source group: `group-004164-dae210929a1a`
Grouped report: `Docs/researches/groups/group-004164-dae210929a1a_research.md`

## `sources/bpf-next/rust/kernel/io/mem.rs`
- Purpose: device-resource-managed MMIO mapping helpers, including optional exclusive region reservation.
- Important symbols: `IoRequest`, `IoMem<SIZE>`, `ExclusiveIoMem<SIZE>`, `iomap[_sized]`, `iomap_exclusive[_sized]`.
- Dependencies/integration: uses `Resource` metadata, `Devres`, `ioremap/ioremap_np/iounmap`, and region reservation via `io::resource`.
- Risks/study notes: exclusive mapping first reserves the region and fails with `EBUSY`; `IoMem::ioremap` rejects zero-sized resources and chooses `ioremap_np` if the resource has `IORESOURCE_MEM_NONPOSTED`; runtime-vs-compile-time bounds behavior follows whether `SIZE` is known.
