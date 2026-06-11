# Research: sources/bpf-next/rust/kernel/pci/io.rs

Source group: `group-004166-009ce0a5fc64`
Grouped report: `Docs/researches/groups/group-004166-009ce0a5fc64_research.md`

## `sources/bpf-next/rust/kernel/pci/io.rs`
- Purpose: PCI MMIO and configuration-space access layer.
- Important symbols: `ConfigSpaceSize`, marker types `Normal`/`Extended`, trait `ConfigSpaceKind`, `ConfigSpace<'a, S>`, macro-generated `IoCapable` impls for config reads/writes, `Bar<const SIZE: usize>`, and `Device<Bound>` helpers `iomap_region*`, `cfg_size`, `config_space*`.
- Dependencies/integration: ties `pci_dev` resources to generic `io::{Io, IoCapable, IoKnownSize, Mmio, MmioRaw}` and `Devres`, so BAR mappings can be managed automatically on device teardown.
- Risks: `Bar::new` must successfully pair `pci_request_region` with `pci_release_region` and `pci_iomap` with `pci_iounmap` across all error paths; the code handles this explicitly. Config-space accessors ignore C return codes, so they are intentionally infallible wrappers around kernel helpers.
- Study notes: the const generic `SIZE` allows compile-time bounds checking for MMIO offsets. `config_space_extended` validates that the device actually exposes 4096-byte config space before constructing the typed accessor.
