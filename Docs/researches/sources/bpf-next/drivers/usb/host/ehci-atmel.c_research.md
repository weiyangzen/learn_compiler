# Research: sources/bpf-next/drivers/usb/host/ehci-atmel.c

Source group: `group-003431-0b76196b8105`
Grouped report: `Docs/researches/groups/group-003431-0b76196b8105_research.md`

## `sources/bpf-next/drivers/usb/host/ehci-atmel.c`
- Purpose: Atmel-specific EHCI platform driver that wraps the generic EHCI core with clock management and a small HSIC tweak.
- Important symbols/config: `atmel_ehci_priv` stores `iclk`, `uclk`, and `clocked`; `ehci_atmel_drv_overrides` only extends private size; HSIC support writes `EHCI_INSNREG08_HSIC_EN` when DT PHY mode is HSIC.
- Dependencies/integration: uses generic EHCI via `ehci_init_driver()`/`usb_add_hcd()`, platform resources, OF compatible `atmel,at91sam9g45-ehci`, clock framework, and PM ops that bracket `ehci_suspend()` / `ehci_resume()` with clock gating.
- Risks: probe requires both clocks; suspend/resume assumes generic EHCI state can be preserved while clocks are gated.
- Study notes: very thin glue layer; most behavior is generic EHCI, with this file mainly handling clocks, resource mapping, and one controller-specific instruction register.
