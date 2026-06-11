# Research: sources/bpf-next/drivers/of/address.c

Source group: `group-002939-02b4062927b4`
Grouped report: `Docs/researches/groups/group-002939-02b4062927b4_research.md`

## `sources/bpf-next/drivers/of/address.c`
Core OF address translation library: it defines bus translators (`struct of_bus`) for PCI, ISA, “default-flags”, and generic buses, then uses them in `__of_translate_address()` to walk parent nodes and interpret `ranges`/`dma-ranges`. Exported helpers cover resource construction (`of_address_to_resource()`, `of_pci_range_to_resource()`), DMA-range parsing (`of_dma_get_range()`, `of_translate_dma_region()`), mapping helpers (`of_iomap()`, `of_io_request_and_map()`), and device coherence/PIO handling. Risks/study notes: behavior depends heavily on `#address-cells`/`#size-cells`, there is an explicit Apple/PowerPC empty-`ranges` quirk, and failures often collapse to `OF_BAD_ADDR`, so tracing `of_match_bus()` and `of_translate_one()` is the best way to study call flow.
