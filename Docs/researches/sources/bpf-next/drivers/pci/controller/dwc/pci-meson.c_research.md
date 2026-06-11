# Research: sources/bpf-next/drivers/pci/controller/dwc/pci-meson.c

Source group: `group-002946-f2a42675778a`
Grouped report: `Docs/researches/groups/group-002946-f2a42675778a_research.md`

## `sources/bpf-next/drivers/pci/controller/dwc/pci-meson.c`
- Purpose: Amlogic Meson host-only glue driver that sequences PHY/resets/clocks, applies payload/read-request tuning, and works around broken root-port class-code reads.
- Important symbols/configuration:
  - `struct meson_pcie` embeds `struct dw_pcie`, a separate config MMIO base, reset controls, reset GPIO, clock handles, and one PHY.
  - Uses `PCIE_CFG0` LTSSM enable and `PCIE_CFG_STATUS12` link bits from a non-DBI config block.
  - Hard-coded max payload and MRRS are both set to 256 bytes.
- Dependencies:
  - Generic PHY, reset controller, GPIO, and clock APIs.
  - DWC own-config mapping plus custom `meson_pcie_rd_own_conf()` to fabricate `PCI_CLASS_DEVICE`.
- Integration role:
  - Probe powers on PHY, asserts controller resets, enables clocks, then hands off to generic DWC host init.
  - Bridge `pci_ops` only override root-port config reads because the controller cannot program class code correctly.
- Risks:
  - No explicit remove/suspend path in the shown code; lifetime cleanup depends mainly on devm and error unwind.
  - Payload size helper silently coerces invalid sizes to 256 bytes with warning.
  - `meson_pcie_get_mems()` tolerates legacy DTs where `elbi` doubles as DBI.
- Study notes: the fabricated class-code read is the most notable quirk; consumers reading root-port config space do not see raw hardware contents.
