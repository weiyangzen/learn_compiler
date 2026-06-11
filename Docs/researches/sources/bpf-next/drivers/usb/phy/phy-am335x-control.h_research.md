# Research: sources/bpf-next/drivers/usb/phy/phy-am335x-control.h

Source group: `group-003448-064503fa2656`
Grouped report: `Docs/researches/groups/group-003448-064503fa2656_research.md`

## `sources/bpf-next/drivers/usb/phy/phy-am335x-control.h`
- Purpose: public interface for the AM335x control helper.
- Important symbols: `struct phy_control`, inline wrappers `phy_ctrl_power()` and `phy_ctrl_wkup()`, `am335x_get_phy_control()`.
- Dependencies: requires `enum usb_dr_mode` and `struct device` from included headers in users.
- Integration role: the abstraction boundary between AM335x PHY instances and the control-module driver.
- Risks: wrappers assume non-NULL function pointers and object.
- Study notes: very small API surface; reading this header makes the split between `phy-am335x.c` and the control driver obvious.
