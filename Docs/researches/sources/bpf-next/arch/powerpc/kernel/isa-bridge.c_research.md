# Research: sources/bpf-next/arch/powerpc/kernel/isa-bridge.c

Source group: `group-000821-d521aeff663a`
Grouped report: `Docs/researches/groups/group-000821-d521aeff663a_research.md`

## `sources/bpf-next/arch/powerpc/kernel/isa-bridge.c`
Purpose: discover, map, and track a legacy ISA bridge from device tree and PCI notifications, establishing the global ISA I/O window.

Important symbols/configuration: `isa_bridge_find_early()` and `isa_bridge_init_non_pci()` perform early OF-based discovery; `process_ISA_OF_ranges()` parses `ranges` and remaps up to 64 KiB of ISA I/O space; `isa_bridge_notify()` updates cached bridge state on PCI add/remove. Global state includes `isa_io_base`, `isa_bridge_devnode`, and exported `isa_bridge_pcidev`.

Dependencies/integration: uses OF range parsing/translation, early or normal mapping helpers (`early_ioremap_range`, `vmap_page_range`, `vunmap_range`), PCI bus notifier registration, and host bridge `io_base_phys`.

Risks: removal path sets `isa_io_base = ISA_IO_BASE` rather than clearing it to zero despite the comment saying otherwise, which is worth scrutinizing; bridge range handling rejects unaligned mappings and falls back to 64 KiB defaults when only PHB base is known.

Study notes: this is platform-plumbing code; the important flow is early OF discovery before PCI is fully enumerated, then notifier-based attachment of the matching PCI device later.
