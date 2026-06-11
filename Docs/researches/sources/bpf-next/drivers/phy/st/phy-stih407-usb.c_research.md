# Research: sources/bpf-next/drivers/phy/st/phy-stih407-usb.c

Source group: `group-002989-022cc0e37fa7`
Grouped report: `Docs/researches/groups/group-002989-022cc0e37fa7_research.md`

## `sources/bpf-next/drivers/phy/st/phy-stih407-usb.c`
- Purpose: STiH407 USB2 picoPHY port driver using syscfg regmap and resets.
- Important symbols: `stih407_usb2_pico_ctrl()` deasserts global reset and sets default port config; `.init` writes default PHY parameters then deasserts per-port reset; `.exit` reasserts only port reset.
- Dependencies/config: DT `st,syscfg` phandle args must supply two register offsets; reset controls named `"global"` and `"port"`.
- Integration role: one PHY instance per port, with shared global reset kept active across ports.
- Risks/study notes: global reset is never reasserted on exit by design; correctness depends on system power management cutting power when all ports are reset. Error handling ignores return from `reset_control_deassert(phy_dev->rstc)` in the helper.
