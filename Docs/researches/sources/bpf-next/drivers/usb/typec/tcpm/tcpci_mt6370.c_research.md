# Research: sources/bpf-next/drivers/usb/typec/tcpm/tcpci_mt6370.c

Source group: `group-003463-b50e6a8ea5be`
Grouped report: `Docs/researches/groups/group-003463-b50e6a8ea5be_research.md`

## `sources/bpf-next/drivers/usb/typec/tcpm/tcpci_mt6370.c`
- Purpose: platform TCPCI driver for MT6370 that adds vendor-ID validation, a canned register patch sequence, optional regulator-backed VBUS sourcing, and a VCONN/AUTOIDLE quirk.
- Important symbols/configuration: `mt6370_reg_init[]` is the main hardware bring-up script, including reset and post-reset delays; `MT6370_VENDOR_ID` and `MT6370_TCPC_DID_A` gate vendor/revision-specific behavior; `mt6370_tcpc_init()` applies the patch and sets `TCPC_FAULT_CTRL` for DID-A silicon; `mt6370_tcpc_set_vconn()` clears `AUTOIDLE` while VCONN is enabled; `mt6370_tcpc_set_vbus()` toggles an optional `"vbus"` regulator only when source state actually changes.
- Dependencies: parent regmap, optional regulator framework, platform IRQ 0, TCPCI core, and PM wake-IRQ helpers (`dev_pm_set_wake_irq` / `dev_pm_clear_wake_irq`).
- Integration role: another PMIC child TCPC implementation, but more defensive than MT6360. It verifies vendor identity before registration, exposes `auto_discharge_disconnect`, and integrates wake IRQ handling with generic PM infrastructure instead of custom suspend/resume ops.
- Risks: `devm_regulator_get_optional()` errors are silently ignored unless the regulator is usable, so deferred probe or real regulator failures can be masked by simply omitting the `set_vbus` callback; the register patch is opaque and revision handling is narrow to a single DID constant.
- Study notes: this file is a good example of a minimal vendor extension model: validate chip, install a fixed init patch, add only the callbacks the generic TCPCI layer cannot infer, and otherwise delegate to `tcpci_irq()`.
