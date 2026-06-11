# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/pci.h

Source group: `group-002578-192f167af754`
Grouped report: `Docs/researches/groups/group-002578-192f167af754_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/pci.h`
- Purpose: public PCI transport header with supported device IDs and registration wrappers.
- Important symbols: Mellanox Spectrum family PCI IDs and `mlxsw_pci_driver_register()/unregister()`, real or stubbed depending on `CONFIG_MLXSW_PCI`.
- Dependencies: Linux PCI headers and `CONFIG_MLXSW_PCI`.
- Integration role: shared entry point for higher-level mlxsw chip drivers to attach to the common PCI transport.
- Risks: disabled-build stub `mlxsw_pci_driver_register()` returns `0`, unlike I2C’s `-ENODEV`; callers must understand that “success” here can mean “PCI transport compiled out”.
- Study notes: supported IDs cover Spectrum through Spectrum-4 only in this visible subset.
