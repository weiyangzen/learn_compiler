# Research: sources/bpf-next/include/dt-bindings/pinctrl/pinctrl-tegra-xusb.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/pinctrl/pinctrl-tegra-xusb.h`
Purpose: Tegra XUSB pad-controller lane-type constants. Important symbols: `TEGRA_XUSB_PADCTL_PCIE` and `TEGRA_XUSB_PADCTL_SATA`. Dependencies: none. Integration: DTS uses these IDs when configuring multiplexed XUSB/PCIe/SATA lanes. Risks/study: values are intentionally minimal and likely map directly to padctl hardware mode selection.
