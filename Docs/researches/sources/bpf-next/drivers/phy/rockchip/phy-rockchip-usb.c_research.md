# Research: sources/bpf-next/drivers/phy/rockchip/phy-rockchip-usb.c

Source group: `group-002988-0b575684d6ef`
Grouped report: `Docs/researches/groups/group-002988-0b575684d6ef_research.md`

## `sources/bpf-next/drivers/phy/rockchip/phy-rockchip-usb.c`
- Purpose: legacy Rockchip USB2 PHY provider for rk3066a/rk3188/rk3288, with optional early USB-to-UART bypass mode.
- Important symbols: `struct rockchip_usb_phy`, `struct rockchip_usb_phy_pdata`, `rockchip_usb_phy_init()`, `rockchip_usb_phy_probe()`, custom fixed-rate `clk480m` ops, and SoC tables `rk3066a_pdata`/`rk3188_pdata`/`rk3288_pdata`.
- Configuration/register model: programs GRF/syscon-backed UOC registers (`UOC_CON0/2/3`) via `regmap_write()` using write-mask helpers like `FIELD_PREP_WM16`; child DT nodes must provide `reg`, optional `phy-reset`, optional `phyclk`, optional `vbus`.
- Dependencies: generic PHY framework, common clock framework, regulator API, reset API, syscon/regmap, DT matching.
- Integration role: exports one PHY per child node and, when not in UART mode, registers a child clock provider for the PHY’s 480 MHz PLL so USB consumers can gate analog power through clock enable/disable.
- Risks: `rockchip_init_usb_uart_common()` writes `UOC_CON3` without adding `regoffs`, which looks asymmetric with the earlier register writes and is easy to audit against hardware docs; power-on enables `vbus` before `clk_prepare_enable()`, but a later clock-enable failure does not roll `vbus` back.
- Study notes: UART bypass is only compiled into built-in kernels (`#ifndef MODULE`) and is triggered by early boot param `rockchip.usb_uart`.
