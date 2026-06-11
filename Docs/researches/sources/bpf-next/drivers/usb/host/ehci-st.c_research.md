# Research: sources/bpf-next/drivers/usb/host/ehci-st.c

Source group: `group-003432-bf1bc67d02f5`
Grouped report: `Docs/researches/groups/group-003432-bf1bc67d02f5_research.md`

## `sources/bpf-next/drivers/usb/host/ehci-st.c`
- Purpose/key symbols: STMicroelectronics-specific platform EHCI driver derived from generic platform glue, with private reset/clock/PHY state in `struct st_ehci_platform_priv`. `st_ehci_platform_reset()` programs `AHB2STBUS_INSREG01` thresholds before `ehci_setup()`, and `st_ehci_platform_power_on/off()` coordinates power/reset lines, optional 48 MHz clock, multiple functional clocks, and PHY init/power state.
- Dependencies/integration/risks: Integrates with `usb_ehci_pdata`, reset/clk/PHY frameworks, pinctrl sleep/default transitions, and DT `st,st-ehci-300x`. Risks include ordering sensitivity in power sequencing, partially optional reset handles (`pwr`, `rst`) flowing into unconditional assert/deassert calls, and clock cleanup paths that rely on careful `clk_put()` ordering.
