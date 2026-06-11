# Research: sources/bpf-next/arch/powerpc/sysdev/indirect_pci.c

Source group: `group-000853-d2817b39254f`
Grouped report: `Docs/researches/groups/group-000853-d2817b39254f_research.md`

## `sources/bpf-next/arch/powerpc/sysdev/indirect_pci.c`
- Purpose: generic indirect PCI config-space access implementation for PowerPC host bridges.
- Key symbols/config: `__indirect_read_config()`, `indirect_write_config()`, `setup_indirect_pci()`, and `hose->indirect_type` flags controlling endian, cfg-type, extended-register, broken-cache-line, and primary-bus quirks.
- Dependencies/integration/risks: central dependency for several board bridges; behavior is highly flag-driven and embeds silicon workarounds in the generic path, with no visible unmap/teardown for the config mappings.
