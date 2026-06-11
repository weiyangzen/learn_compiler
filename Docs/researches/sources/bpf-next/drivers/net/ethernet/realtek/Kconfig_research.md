# Research: sources/bpf-next/drivers/net/ethernet/realtek/Kconfig

Source group: `group-002630-b89e7fa66ad1`
Grouped report: `Docs/researches/groups/group-002630-b89e7fa66ad1_research.md`

## `sources/bpf-next/drivers/net/ethernet/realtek/Kconfig`
- Purpose: Kconfig menu for Realtek Ethernet drivers in this subtree.
- Important symbols/config: vendor gate `NET_VENDOR_REALTEK`; legacy 10/100 drivers `8139CP` and `8139TOO`; tuning toggles `8139TOO_PIO`, `8139TOO_TUNE_TWISTER`, `8139TOO_8129`, `8139_OLD_RX_RESET`; newer drivers `R8169`, optional `R8169_LEDS`, and `RTASE`.
- Dependencies/integration: symbol selections match the Realtek Makefile and driver feature requirements (`CRC32`, `MII`, `PHYLIB`, `FW_LOADER`, `LEDS_TRIGGER_NETDEV`, etc.).
- Risks/study notes: multiple mutually relevant drivers coexist; both 8139 drivers contain runtime chip checks to steer the right hardware to the right driver despite overlapping PCI IDs.
