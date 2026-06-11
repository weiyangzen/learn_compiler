# Research: sources/bpf-next/drivers/usb/typec/tcpm/tcpci_mt6360.c

Source group: `group-003463-b50e6a8ea5be`
Grouped report: `Docs/researches/groups/group-003463-b50e6a8ea5be_research.md`

## `sources/bpf-next/drivers/usb/typec/tcpm/tcpci_mt6360.c`
- Purpose: platform TCPCI driver for the MT6360 PMIC-integrated Type-C controller, mostly supplying an initialization sequence and delegating runtime behavior to the generic `tcpci_irq()` path.
- Important symbols/configuration: vendor registers `MT6360_REG_*` hold debounce, DRP timing, PHY, VCONN current-limit, and reset controls; `mt6360_tcpc_init()` performs a software reset, masks alerts, enables I2C timeout reset, sets CC debounce/DRP timing, enables VCONN current limit and Rp oneshot detection, then programs BMC PHY tuning and AUTOIDLE/shipping mode.
- Dependencies: parent-device regmap via `dev_get_regmap()`, platform IRQ named `"PD_IRQB"`, and TCPCI core registration through `tcpci_register_port()`. No local VBUS/VCONN callbacks are supplied beyond init.
- Integration role: this is a small MFD child driver. The parent PMIC owns the register bus; this child contributes TCPCI bring-up values and forwards interrupts into the core stack.
- Risks: all tuning values are hard-coded magic numbers with minimal rationale; there is no vendor/device-ID validation before programming the regmap; `device_init_wakeup(&pdev->dev, true)` ignores its return value; cleanup is manual rather than `devm_add_action_or_reset`, so probe/remove flow is more fragile than the other drivers.
- Study notes: compared with the Maxim and RT1711H drivers, this file intentionally stays thin. The meaningful behavior is almost entirely in the init sequence; once registered, generic TCPCI handles the rest.
