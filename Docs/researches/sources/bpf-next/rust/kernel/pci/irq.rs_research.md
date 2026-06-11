# Research: sources/bpf-next/rust/kernel/pci/irq.rs

Source group: `group-004166-009ce0a5fc64`
Grouped report: `Docs/researches/groups/group-004166-009ce0a5fc64_research.md`

## `sources/bpf-next/rust/kernel/pci/irq.rs`
- Purpose: PCI IRQ vector allocation and request-registration helpers with devres-backed cleanup.
- Important symbols: `IrqType`, `IrqTypes`, `IrqVector<'a>`, `TryInto<IrqRequest<'a>> for IrqVector`, internal `IrqVectorRegistration`, and `Device<Bound>` methods `alloc_irq_vectors`, `request_irq`, `request_threaded_irq`.
- Dependencies/integration: wraps `pci_alloc_irq_vectors`, `pci_irq_vector`, `pci_free_irq_vectors`, and generic kernel IRQ registration types. Cleanup is tied to device lifetime through `devres::register`.
- Risks: `IrqVector<'a>` validity depends on the associated vector allocation staying alive; the design ties vectors to `&Device<Bound>` and a devres registration to reduce misuse, but callers still need to keep allocation/usage ordering sane.
- Study notes: `IrqTypes::with` is a simple flag builder. The API returns a `RangeInclusive<IrqVector>` because successful allocation yields a contiguous 0-based vector index range.
