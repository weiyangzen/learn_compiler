# Research: sources/bpf-next/drivers/phy/amlogic/phy-meson-g12a-usb2.c

Source group: `group-002973-f2e77701081f`
Grouped report: `Docs/researches/groups/group-002973-f2e77701081f_research.md`

## `sources/bpf-next/drivers/phy/amlogic/phy-meson-g12a-usb2.c`
- Purpose: USB2 PHY driver for G12A/A1, programming a large internal register file including MPLL and per-SoC analog tuning.
- Important symbols: `phy_meson_g12a_usb2_init()` performs clock enable, reset, MPLL setup (`PHY_CTRL_R16..R18`), per-SoC analog tuning (`PHY_CTRL_R4`, `R13`, `R21`), and disconnect threshold programming. `meson_soc_id` selects G12A vs A1 behavior.
- Dependencies: MMIO regmap, `"xtal"` clock, `"phy"` reset, generic PHY API. `of_device_get_match_data()` supplies SoC ID from compatibles `"amlogic,g12a-usb2-phy"` and `"amlogic,a1-usb2-phy"`.
- Integration role: standalone UTMI PHY provider with bus width fixed to 8; consumers rely on init/exit only, with mode handled over UTMI rather than `set_mode`.
- Risks: long sequence of magic tuning values; lock status bits exist in register definitions but are not polled. Probe deasserts reset before creating the PHY, then init resets again. Behavior differences are only partially abstracted by `soc_id`.
- Study notes: this is a bring-up recipe rather than a dynamic controller; read the `init()` body as the spec.
