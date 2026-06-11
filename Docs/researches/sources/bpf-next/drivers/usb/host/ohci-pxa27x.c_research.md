# Research: sources/bpf-next/drivers/usb/host/ohci-pxa27x.c

Source group: `group-003435-0f437c124afd`
Grouped report: `Docs/researches/groups/group-003435-0f437c124afd_research.md`

## `sources/bpf-next/drivers/usb/host/ohci-pxa27x.c`
- PXA27x/PXA3x glue that programs SoC-specific host registers, power-management mode, and per-port VBUS regulators while delegating transfer scheduling to generic OHCI code.
- Important symbols/config: register block macros (`UHCHR`, `UHCRHDA`, etc.), private `struct pxa27x_ohci`, `pxa27x_ohci_select_pmm()`, `pxa27x_ohci_set_vbus_power()`, `pxa27x_ohci_hub_control()`, `pxa27x_setup_hc()/reset_hc()/start_hc()/stop_hc()`, DT parser `ohci_pxa_of_init()`, and PM hooks.
- Dependencies/integration: consumes `struct pxaohci_platform_data`, optional DT-derived platform data, regulators, clocks, and overrides generic `hub_control` at init time. Risks/study notes: this file mixes OHCI-generic root-hub logic with SoC-local power control, and explicitly overrides `ohci->num_ports = 3` because hardware reports `NDP` incorrectly.
