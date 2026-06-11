# Research: sources/bpf-next/drivers/pci/pcie/portdrv.h

Source group: `group-002961-cdb622a6eb5f`
Grouped report: `Docs/researches/groups/group-002961-cdb622a6eb5f_research.md`

## `sources/bpf-next/drivers/pci/pcie/portdrv.h`
- Internal contract header for the port bus. It defines service bit assignments, `struct pcie_device`, `struct pcie_port_service_driver`, and config-gated prototypes/stubs for each service.
- Important symbols/configuration: `PCIE_PORT_SERVICE_*` masks and shifts are the service ABI inside this directory; `set_service_data()/get_service_data()` provide generic per-service private storage; compile-time stubs hide unavailable subsystems behind `CONFIG_PCIEAER`, `CONFIG_PCIE_PME`, `CONFIG_PCIE_DPC`, and `CONFIG_CXL_RAS`.
- Integration role: every port service driver includes this header, and `portdrv.c` uses its structures for child-device creation, bus matching, and PM dispatch.
- Study notes: this is the smallest file but the best entry point for understanding how service drivers plug into the shared PCIe port bus model.
