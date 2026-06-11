# Research: sources/bpf-next/drivers/pinctrl/mvebu/pinctrl-armada-375.c

Source group: `group-003012-dfe02a534787`
Grouped report: `Docs/researches/groups/group-003012-dfe02a534787_research.md`

## `sources/bpf-next/drivers/pinctrl/mvebu/pinctrl-armada-375.c`
- Armada 375 MPP description file using the shared mvebu core, with a dense mix of NAND, SPI, SD, Ethernet, LED, PTP, UART, SATA, PCIe, and device-bus muxing.
- Key data are `mv88f6720_mpp_modes[]`, `mv88f6720_mpp_controls[]`, and the three GPIO ranges totaling 67 GPIOs.
- Visible risk: the control descriptor is `MPP_FUNC_CTRL(0, 69, ...)` while the mode table shown only defines up to `MPP_MODE(66, ...)` and probe uses `ARRAY_SIZE(mv88f6720_mpp_modes)`, so the control span and mode table appear inconsistent in this file.
