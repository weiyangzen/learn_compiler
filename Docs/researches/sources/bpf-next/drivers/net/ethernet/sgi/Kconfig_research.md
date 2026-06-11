# Research: sources/bpf-next/drivers/net/ethernet/sgi/Kconfig

Source group: `group-002649-90fd07225ded`
Grouped report: `Docs/researches/groups/group-002649-90fd07225ded_research.md`

## `sources/bpf-next/drivers/net/ethernet/sgi/Kconfig`
- Purpose: Kconfig menu for SGI Ethernet drivers.
- Important symbols/configuration: `NET_VENDOR_SGI` is the vendor gate; `SGI_IOC3_ETH` is a bool depending on `PCI && SGI_MFD_IOC3`; `SGI_O2MACE_ETH` is a tristate depending on `SGI_IP32=y`.
- Dependencies: selects `CRC16`, `CRC32`, and `MII` for IOC3.
- Integration role: controls whether `ioc3-eth.o` and `meth.o` are built.
- Risks: `SGI_O2MACE_ETH` depends on `SGI_IP32=y`, not `m`, so it is tightly coupled to that platform build mode.
- Study notes: vendor menu says answering `N` only skips subquestions; it does not itself change kernel behavior unless child configs would have been selected.
