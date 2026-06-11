# Research: sources/bpf-next/drivers/usb/phy/phy-fsl-usb.c

Source group: `group-003448-064503fa2656`
Grouped report: `Docs/researches/groups/group-003448-064503fa2656_research.md`

## `sources/bpf-next/drivers/usb/phy/phy-fsl-usb.c`
- Purpose: large Freescale OTG transceiver driver implementing a full OTG FSM adapter, timer framework, SRP/HNP support, ID/VBUS handling, and coordination with host/gadget controller drivers.
- Important symbols: global `fsl_otg_dev`, timer objects (`a_wait_vrise_tmr`, etc.), `struct fsl_otg`, `fsl_otg_*` action functions, `fsl_otg_isr`, `usb_otg_start`, `fsl_otg_conf`.
- Dependencies/configuration: relies on `phy-fsl-usb.h`, `otg-fsm` interfaces, platform data (`struct fsl_usb2_platform_data`), shared controller MMIO, and suspend/resume entry points on associated host/gadget devices. PPC32 gets endian-selectable MMIO helpers.
- Integration role: acts as the OTG policy engine around a Freescale dual-role controller. It owns the `usb_phy`, OTG FSM ops, shared interrupt handling, controller reset/mode programming, and timed OTG protocol events.
- Risks: extensive global singleton state (`usb_dr_regs`, `fsl_otg_dev`, timer globals), direct calls into other drivers’ PM methods, shared IRQ/resource assumptions, and hand-rolled timer list logic. `fsl_otg_get_timer()` visibly returns `a_wait_vrise_tmr` for every enum case, which looks suspicious from the code shown.
- Study notes: treat this as two layers: hardware actions (`drv_vbus`, `loc_conn`, ULPI writes) and OTG protocol orchestration (timers/FSM callbacks). The timer setup and `usb_otg_start()` initialization sequence are central.
