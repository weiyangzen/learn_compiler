# Research: sources/bpf-next/drivers/usb/chipidea/core.c

Source group: `group-003400-8f4f75bacc63`
Grouped report: `Docs/researches/groups/group-003400-8f4f75bacc63_research.md`

## `sources/bpf-next/drivers/usb/chipidea/core.c`
- Purpose: main ChipIdea HDRC core driver: register-map setup, PHY init, host/gadget/OTG role discovery and startup, IRQ dispatch, extcon/role-switch integration, power management, sysfs/debug hooks, and child-device factory helpers.
- Important symbols: register offset tables `ci_regs_nolpm/lpm`, `hw_device_init()`, `hw_phymode_configure()`, `ci_usb_phy_init()/exit()`, `ci_platform_configure()`, `hw_device_reset()`, `ci_irq_handler()`, `ci_get_platdata()`, `ci_hdrc_add_device()/remove_device()`, `ci_hdrc_probe()/remove()`, PM callbacks.
- Dependencies/integration: central coordinator for `bits.h`, `ci.h`, `host.h`, `udc.h`, `otg.h`, `otg_fsm.h`, extcon, role switch, PHY, regulator, pinctrl, and runtime PM.
- Risks/study notes: the static global `ci_role_switch` descriptor is mutated in `ci_get_platdata()` by setting `fwnode`, which is notable in multi-device scenarios because the descriptor object is shared. Power-loss recovery is explicitly handled by checking `ENDPTLISTADDR` and queuing `power_lost_work`, so resume behavior is more than simple state restore.
