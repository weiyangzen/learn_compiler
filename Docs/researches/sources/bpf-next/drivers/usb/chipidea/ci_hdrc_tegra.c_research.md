# Research: sources/bpf-next/drivers/usb/chipidea/ci_hdrc_tegra.c

Source group: `group-003400-8f4f75bacc63`
Grouped report: `Docs/researches/groups/group-003400-8f4f75bacc63_research.md`

## `sources/bpf-next/drivers/usb/chipidea/ci_hdrc_tegra.c`
- Purpose: Tegra glue driver handling reset sequencing, Tegra PHY ownership, runtime PM clock gating, optional double-reset host quirk, and child `ci_hdrc` setup.
- Important symbols: `struct tegra_usb`, SoC info tables, `tegra_usb_reset_controller()`, `tegra_usb_notify_event()`, `tegra_usb_internal_port_reset()`, `tegra_ehci_hub_control()`, `tegra_usb_enter_lpm()`, `tegra_usb_probe()/remove()`.
- Dependencies/integration: hooks custom `enter_lpm`, `hub_control`, and notify-event callbacks into generic ChipIdea core; depends on Tegra-specific reset/OPP/PHY frameworks and EHCI internals.
- Risks/study notes: comments make clear that touching some controller registers before PHY/clock enable can hang the CPU. The custom hub-control path is only active for the “needs-double-reset” quirk, so role/port behavior is platform-specific.
