# Research: sources/bpf-next/drivers/clk/davinci/da8xx-cfgchip.c

Source group: `group-001101-061f4724f938`
Grouped report: `Docs/researches/groups/group-001101-061f4724f938_research.md`

## `sources/bpf-next/drivers/clk/davinci/da8xx-cfgchip.c`
Purpose: clock driver for DA8xx CFGCHIP syscon bits, covering simple gates, muxes, and USB PHY clocks.

Important symbols/configuration: `da8xx_cfgchip_gate_clk` / `_mux_clk` wrappers, `da8xx_cfgchip_gate_clk_register()`, `da8xx_cfgchip_mux_clk_register()`, USB-specific `da8xx_usb0_clk48` and `da8xx_usb1_clk48`, OF match table `da8xx_cfgchip_of_match`, legacy `platform_device_id` table, `postcore_initcall`. Special clock definitions include `ehrpwm_tbclk`, `div4.5`, `async1`, `async3`, and USB PHY clocks.

Dependencies: regmap-backed syscon access, common clock framework, OF clock providers, DA8xx CFGCHIP register macros from `linux/mfd/da8xx-cfgchip.h`, platform data fallback.

Integration role: exposes CFGCHIP-controlled clocks to both old-style clkdev consumers (`clk_hw_register_clkdev()`) and DT consumers (`devm_of_clk_add_hw_provider()`), and establishes default parents for legacy boards.

Risks: many `clk_hw_register_clkdev()` / `clk_set_parent()` calls ignore return status; USB0 enable path depends on temporary enabling of `fck` and polling `PHYCLKGD`; several defaults are hard-coded “for existing boards” instead of discovered from firmware. `regmap_read()` return values are ignored in enable-state queries.

Study notes: this file mixes two discovery models cleanly: OF nodes use provider registration, non-DT paths use explicit clkdev names like `"da850-psc0"` and `"da8xx-usb-phy"`.
