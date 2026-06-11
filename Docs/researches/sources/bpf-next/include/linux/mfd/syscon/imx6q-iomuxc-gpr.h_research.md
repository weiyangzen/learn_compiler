# Research: sources/bpf-next/include/linux/mfd/syscon/imx6q-iomuxc-gpr.h

Source group: `group-003780-4aef389a097d`
Grouped report: `Docs/researches/groups/group-003780-4aef389a097d_research.md`

## `sources/bpf-next/include/linux/mfd/syscon/imx6q-iomuxc-gpr.h`
Massive i.MX6 IOMUXC GPR register/bit definition header for audio clock muxing, PCIe/SATA tuning, LVDS/MIPI/HDMI muxes, QoS, ENET clocking, and SoC-specific extensions. This is a shared hardware control surface used by display, PCIe, Ethernet, SATA, audio, and debug-related drivers. Risk is extremely high semantic density: many fields are SoC- or speed-grade-specific and encode analog tuning values, so callers must use only the subset documented for their exact variant.
