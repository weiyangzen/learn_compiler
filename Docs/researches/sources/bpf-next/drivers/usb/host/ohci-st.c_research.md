# Research: sources/bpf-next/drivers/usb/host/ohci-st.c

Source group: `group-003435-0f437c124afd`
Grouped report: `Docs/researches/groups/group-003435-0f437c124afd_research.md`

## `sources/bpf-next/drivers/usb/host/ohci-st.c`
- STMicroelectronics-specific platform glue with resets, multiple clocks, optional fixed 48 MHz clock programming, and PHY power control.
- Important symbols/config: private `struct st_ohci_platform_priv`, `st_ohci_platform_power_on/off()`, probe/remove, PM ops, OF match `"st,st-ohci-300x"`, and override table setting product description plus private storage size.
- Dependencies/integration: combines reset-control, PHY framework, OF clocks, `usb_ohci_pdata` defaults, and generic OHCI runtime. Risks/study notes: sequencing is strict here: deassert power/reset, optionally set `clk48`, enable clocks, `phy_init/power_on`; power-off reverses that and is the main failure-path study target.
