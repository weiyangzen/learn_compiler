# Research: sources/bpf-next/drivers/phy/renesas/phy-rcar-gen3-usb3.c

Source group: `group-002986-e5dc94e653f9`
Grouped report: `Docs/researches/groups/group-002986-e5dc94e653f9_research.md`

## `sources/bpf-next/drivers/phy/renesas/phy-rcar-gen3-usb3.c`
- Purpose: minimal Renesas Gen3 USB3 PHY driver that mainly selects the reference clock source, optionally enables SSC, and forces VBUS detection.
- Important symbols/config: `struct rcar_gen3_usb3` stores MMIO base, one PHY, `ssc_range`, and booleans indicating whether `usb3s_clk` or `usb_extal` are present. `rcar_gen3_phy_usb3_select_usb_extal()` is the main init path when the external oscillator is used.
- Dependencies/integration: depends on generic PHY, DT clocks named `usb3s_clk` and `usb_extal`, runtime PM, and `renesas,ssc-range`. Registers one simple PHY provider with `of_phy_simple_xlate`.
- Risks/study notes: there is no power-off or suspend path beyond `pm_runtime_disable()` on remove, so the model assumes the hardware/consumer lifecycle is simple. Clock availability is inferred from `clk_get_rate()` after temporary enable, and unsupported SSC ranges only log an error and skip SSC programming.
