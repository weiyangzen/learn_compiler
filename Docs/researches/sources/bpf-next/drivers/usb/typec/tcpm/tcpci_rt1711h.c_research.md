# Research: sources/bpf-next/drivers/usb/typec/tcpm/tcpci_rt1711h.c

Source group: `group-003463-b50e6a8ea5be`
Grouped report: `Docs/researches/groups/group-003463-b50e6a8ea5be_research.md`

## `sources/bpf-next/drivers/usb/typec/tcpm/tcpci_rt1711h.c`
- Purpose: I2C TCPCI driver for Richtek RT1711H-family parts (`rt1711h`, `rt1715`, `et7304`) with family-specific PHY tuning, DRP startup control, adaptive CC filter programming, and optional PD3.0 extended-message enablement.
- Important symbols/configuration: `rt1711h_chip_info` carries per-variant knobs (`rxdz_sel`, `enable_pd30_extended_message`); `rt1711h_init()` programs auto-idle/shipping mode, I2C timeout reset, DRP timing, and PHY parameters; `rt1711h_set_vbus()` caches source state in `src_en` to avoid redundant regulator toggles; `rt1711h_set_vconn()` disables `AUTOIDLE` while VCONN is on; `rt1711h_init_cc_params()` derives CC voltage interpretation from `TCPC_CC_STATUS` and `TCPC_ROLE_CTRL` and adjusts vendor RX threshold bits accordingly; `rt1711h_start_drp_toggling()` directly writes `TCPC_ROLE_CTRL` based on requested Rp/Rd mode.
- Dependencies: regmap over I2C, mandatory `"vbus"` regulator, generic TCPCI/TCPM helpers such as `tcpci_to_typec_cc()` and `tcpc_presenting_rd()`, plus threaded low-level IRQ handling.
- Integration role: this driver does more pre-processing than the MT6360/MT6370 drivers. It intercepts CC-status interrupts to suppress the spurious event caused by local toggling and to retune the PHY before handing control to `tcpci_irq()`.
- Risks: probe has no `devm_add_action_or_reset()` for `tcpci_unregister_port()`, so failures after successful registration can leak the TCPCI port registration; `enable_irq_wake(client->irq)` ignores errors; many register values are undocumented magic constants; the driver assumes a mandatory VBUS regulator even if a board only needs sink behavior.
- Study notes: the adaptive CC-threshold logic is the unique part worth tracing carefully. Variant selection is entirely data-driven through `i2c`/`of` match tables, with RT1715/ET7304 enabling extended messages and a specific `rxdz_sel` policy while plain RT1711H keeps defaults.
