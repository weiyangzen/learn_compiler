# Research: sources/bpf-next/drivers/pci/controller/pci-ixp4xx.c

Source group: `group-002949-998c08b89966`
Grouped report: `Docs/researches/groups/group-002949-998c08b89966_research.md`

## `sources/bpf-next/drivers/pci/controller/pci-ixp4xx.c`
- Purpose: Intel IXP4xx PCI host-controller driver using indirect config cycles, local controller-config-port accesses, static 64 MiB memory/DMA window programming, and ARM abort handling for PCI faults.
- Important symbols: `ixp4xx_pci_read_indirect()` / write program non-posted indirect transaction registers; `ixp4xx_config_addr()` builds type 0/type 1 config addresses with the controller’s unusual root-bus device encoding; `ixp4xx_crp_*` helpers access the controller’s own config space; probe programs BAR windows, retry timeout, endianness/byte-lane settings, and enables master/memory.
- Dependencies: Uses DT resource lists from `pci_host_bridge`, raw MMIO accessors for CPU-endian controller registers, ARM fault hook when `CONFIG_ARM`, and standard PCI host probe.
- Integration role: Legacy embedded host bridge driver that directly initializes controller hardware and then exposes a scanned PCI bus.
- Risks: Strong hardware assumptions: memory and DMA windows must each be exactly 64 MiB; IO mapping address must be 256-byte aligned; erratum handling for IXP42x repeatedly hammers config reads; ARM abort-hook singleton makes this inherently global-ish for the platform.
- Study notes: The endian comment is critical: controller registers use native-endian raw access, but downstream PCI device accesses stay little-endian. Also note the distinction between NP indirect transactions and CRP local config accesses.
