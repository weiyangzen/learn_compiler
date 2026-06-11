# Research: sources/bpf-next/drivers/usb/renesas_usbhs/rza2.c

Source group: `group-003450-a7de1009c709`
Grouped report: `Docs/researches/groups/group-003450-a7de1009c709_research.md`

## `sources/bpf-next/drivers/usb/renesas_usbhs/rza2.c`
- Purpose: platform glue for Renesas USBHS on RZ/A2 and RZ/G2L-class SoCs; acquires the PHY, toggles suspend/PLL-related state, and exposes per-SoC `renesas_usbhs_platform_info`.
- Important symbols: `usbhs_rza2_hardware_init()` gets `phy_get(..., "usb")` and stores it in `usbhs_priv`; `usbhs_rza2_power_ctrl()` calls `phy_init()/phy_power_on()` on enable and `phy_power_off()/phy_exit()` on disable, while also manipulating `SUSPMODE` via `usbhs_bset(...)`; `usbhs_rza2_plat_info` and `usbhs_rzg2l_plat_info` differ mainly in `driver_param.has_new_pipe_configs`.
- Dependencies: Linux PHY API, platform device plumbing, and USBHS internal helpers/macros from `common.h` and `rza.h`.
- Integration role: this file is the SoC-specific callback bundle consumed by the generic Renesas USBHS core.
- Risks: enable path sets `SUSPM` and waits 100 us before `phy_power_on()` but does not undo `phy_init()` if `phy_power_on()` fails; disable path ignores return codes; `base` argument is unused here.
- Study notes: the only visible SoC distinction is the exported `driver_param`; RZ/A2 enables `has_new_pipe_configs`, RZ/G2L does not.
