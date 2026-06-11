# Research: sources/bpf-next/drivers/net/phy/mscc/Makefile

Source group: `group-002697-22c5d80705b2`
Grouped report: `Docs/researches/groups/group-002697-22c5d80705b2_research.md`

## `sources/bpf-next/drivers/net/phy/mscc/Makefile`
- Purpose: build composition for the MSCC/Microsemi PHY driver objects.
- Important symbols/configuration: `obj-$(CONFIG_MICROSEMI_PHY) := mscc.o`; always links `mscc_main.o` and `mscc_serdes.o`; conditionally adds `mscc_macsec.o` under `CONFIG_MACSEC` and `mscc_ptp.o` under `CONFIG_NETWORK_PHY_TIMESTAMPING`.
- Dependencies: build-time dependency wiring only; feature slices are gated by Kconfig rather than runtime stubs here.
- Integration role: shows the MSCC driver is split into core, serdes, optional MACsec, and optional PTP objects, matching the conditional declarations in `mscc.h`.
- Risks: feature presence changes the object list, so headers must keep stubbed APIs consistent with these Kconfig combinations.
- Study notes: useful as an index for where timestamping and MACsec logic live even though those source files are not part of this work item.
