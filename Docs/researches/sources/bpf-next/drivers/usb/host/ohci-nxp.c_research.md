# Research: sources/bpf-next/drivers/usb/host/ohci-nxp.c

Source group: `group-003435-0f437c124afd`
Grouped report: `Docs/researches/groups/group-003435-0f437c124afd_research.md`

## `sources/bpf-next/drivers/usb/host/ohci-nxp.c`
- Bus-glue driver for NXP/LPC32xx OHCI hardware, including external ISP1301 transceiver bring-up and host/VBUS control.
- Important symbols/config: `isp1301_configure_lpc32xx()`, `isp1301_vbus_on/off()`, `ohci_nxp_start_hc()/stop_hc()`, `ohci_hcd_nxp_probe()/remove()`, OF match `"nxp,ohci-nxp"`, global `isp1301_i2c_client`.
- Dependencies/integration: depends on I2C ISP1301 helpers, platform resources, clocks, `ohci_init_driver()`, and generic OHCI HCD add/remove flow. Risks/study notes: global transceiver client state is non-reentrant, raw `ioremap()` of fixed config registers is platform-specific, and suspend/resume is explicitly absent.
