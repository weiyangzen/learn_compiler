# Research: sources/bpf-next/drivers/pinctrl/tegra/pinctrl-tegra-xusb.c

Source group: `group-003065-3c3ffc6a1039`
Grouped report: `Docs/researches/groups/group-003065-3c3ffc6a1039_research.md`

## `sources/bpf-next/drivers/pinctrl/tegra/pinctrl-tegra-xusb.c`
- Purpose: Tegra124 legacy XUSB pad controller driver that combines pinctrl/pinmux/pinconf over XUSB lanes with PHY provider support for PCIe and SATA.
- Important symbols/configuration: SoC description structs (`tegra_xusb_padctl_soc`, `..._lane`, `..._function`), DT parser for `nvidia,function`, `nvidia,lanes`, and `nvidia,iddq`, lane mux writer `tegra_xusb_padctl_pinmux_set()`, IDDQ pinconf get/set, power sequencing helpers (`tegra_xusb_padctl_enable/disable`), PHY ops (`pcie_phy_ops`, `sata_phy_ops`), Tegra124 lane/function tables, and exported legacy probe/remove entrypoints.
- Dependencies: pinctrl core, pinctrl-utils helpers, reset controller, PHY framework, device tree, and register definitions from `dt-bindings/pinctrl/pinctrl-tegra-xusb.h`.
- Integration role: exposes XUSB lane muxing to DT pinctrl users and also publishes PHY handles via `of_phy_provider` so PCIe/SATA consumers can power up shared pad PLL hardware.
- Risks: `sata_phy_power_off()` uses `value |= ~XUSB_PADCTL_IOPHY_MISC_PAD_S0_CTL1_IDDQ_OVRD` and `...IDDQ`, which appears to set nearly every bit in the register rather than the intended bits only. The lane-function encoding depends on function index position inside each lane’s `funcs[]`, so table ordering is part of the ABI.
- Study notes: groups are synonymous with lanes/pins, always one pin per group. The driver is explicitly “legacy” for Tegra124 and avoids `of_device_get_match_data()` because matching is split from a newer driver not shown here.
