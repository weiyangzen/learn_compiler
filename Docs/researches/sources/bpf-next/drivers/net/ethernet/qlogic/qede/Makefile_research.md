# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qede/Makefile

Source group: `group-002623-6baf08a4e173`
Grouped report: `Docs/researches/groups/group-002623-6baf08a4e173_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qede/Makefile`
- Kbuild manifest for the `qede` netdev driver object.
- `obj-$(CONFIG_QEDE) := qede.o` makes the whole driver conditional on `CONFIG_QEDE`.
- `qede-y` always includes `qede_main.o`, `qede_fp.o`, `qede_filter.o`, `qede_ethtool.o`, and `qede_ptp.o`, so filter control and ethtool support are baseline parts of the driver rather than optional add-ons.
- `qede_dcbnl.o` is compiled only with `CONFIG_DCB`, and `qede_rdma.o` only with `CONFIG_QED_RDMA`, matching the conditional APIs exposed in `qede.h`.
- Study note: this file is the quickest way to identify the driver’s major compilation units and optional feature slices before reading the C sources.
