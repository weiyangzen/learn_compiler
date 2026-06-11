# Research: sources/bpf-next/include/linux/of_address.h

Source group: `group-003794-6514b2114d5b`
Grouped report: `Docs/researches/groups/group-003794-6514b2114d5b_research.md`

## `sources/bpf-next/include/linux/of_address.h`
- DT address translation/resource extraction layer. It maps `reg`, `ranges`, and `dma-ranges` data into CPU addresses, `struct resource`, and MMIO mappings.
- Important symbols/config: `struct of_pci_range_parser` / `struct of_pci_range`, `of_translate_address()`, `of_translate_dma_address()`, `of_address_to_resource()`, `of_iomap()`, `of_property_read_reg()`, and parser iteration macros. `CONFIG_OF_ADDRESS` controls most real implementations; plain `CONFIG_OF` still exposes `of_address_to_resource()` / `of_iomap()`.
- Dependencies/integration: builds directly on `of.h`, `ioport.h`, and `io.h`; bridges DT encodings into generic resource/MMIO consumers and PCI host parsing.
- Risks/study notes: disabled-config stubs return `OF_BAD_ADDR`, `IOMEM_ERR_PTR(-EINVAL)`, `-ENOSYS`, or false, so users must distinguish “feature absent” from “bad DT data”. `of_range_count()` depends on parser state before iteration; after partial consumption it reports remaining entries, not total count.
