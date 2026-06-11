# Research: sources/bpf-next/include/linux/of_pci.h

Source group: `group-003794-6514b2114d5b`
Grouped report: `Docs/researches/groups/group-003794-6514b2114d5b_research.md`

## `sources/bpf-next/include/linux/of_pci.h`
- Narrow OF/PCI glue. It finds child nodes by `devfn`, extracts PCI `devfn` from nodes, applies probe-only policy, and maps PCI interrupts through OF IRQ code.
- Important symbols/config: `of_pci_find_child_device()`, `of_pci_get_devfn()`, `of_pci_check_probe_only()`, `of_irq_parse_and_map_pci()`. DT/PCI helpers require both `CONFIG_OF` and `CONFIG_PCI`; IRQ mapping additionally depends on `CONFIG_OF_IRQ`.
- Dependencies/integration: consumed by PCI host and endpoint enumeration paths that need DT metadata.
- Risks/study notes: stub values are mixed (`NULL`, `-EINVAL`, `0`), so callers cannot assume uniform errno-style failure behavior.
