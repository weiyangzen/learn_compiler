# Research: sources/bpf-next/arch/mips/alchemy/common/usb.c

Source group: `group-000767-59a67cc5fc3a`
Grouped report: `Docs/researches/groups/group-000767-59a67cc5fc3a_research.md`

## `sources/bpf-next/arch/mips/alchemy/common/usb.c`
Purpose: shared USB block power/access management for multiple Alchemy CPU families, plus USB-related syscore suspend/resume.

Important symbols/configuration: per-family control paths `au1000_usb_control`, `au1200_usb_control`, `au1300_usb_control`; `alchemy_usb_control()` is the exported runtime API guarded by `alchemy_usb_lock`; family init functions program controller/PHY access defaults; PM helpers save minimal routing/config state in `alchemy_usb_pmdata` and restore it via syscore ops.

Dependencies: clock framework (`usbh_clk` on older chips), family-specific MMIO register definitions, and platform USB drivers that call `alchemy_usb_control()` through pdata callbacks.

Integration role: common USB abstraction used by `common/platform.c` EHCI/OHCI device registration and by suspend/resume sequencing.

Risks: strong hardware assumptions encoded as magic delays and undocumented bits (`USBCFG_UNKNOWN`, coherent-access bits, `USB_DWC_CTRL4` left untouched); suspend state saving is intentionally incomplete for some blocks and relies on drivers/firmware for the rest; older OHCI path polls reset-done forever.

Study notes: split the file mentally into Au1000/Au1550 OHCI-only path, Au1200 unified `USBCFG` path, and Au1300 DWC/PHY path.
