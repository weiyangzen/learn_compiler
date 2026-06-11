# Research: sources/bpf-next/drivers/usb/typec/tcpm/qcom/qcom_pmic_typec_port.c

Source group: `group-003462-e215f59fba29`
Grouped report: `Docs/researches/groups/group-003462-e215f59fba29_research.md`

## `sources/bpf-next/drivers/usb/typec/tcpm/qcom/qcom_pmic_typec_port.c`
- **Purpose:** Qualcomm PMIC Type-C port backend implementing CC/VBUS/VCONN control and IRQ-driven state change reporting for TCPM.
- **Key symbols/config:** `struct pmic_typec_port` holds regulator-backed VBUS state, CC debounce state, IRQ metadata, and a register lock. `qcom_pmic_typec_port_get_cc()` decodes attached-role status from `TYPEC_MISC_STATUS_REG` plus source/sink-specific status registers. `qcom_pmic_typec_port_set_vbus()` toggles a regulator and waits for vSafe0V/vSafe5V via `regmap_read_poll_timeout()`.
- **Dependencies/integration:** Uses Qualcomm PMIC register blocks through regmap, a `vdd-vbus` regulator, delayed work for a 2 ms CC debounce, and multiple named platform IRQs to notify TCPM via `tcpm_cc_change()` / `tcpm_vbus_change()`.
- **Risks:** `set_cc()` mostly programs source current or sink-only mode bookkeeping, but visible code never writes the computed `mode` into `TYPEC_MODE_CFG_REG`; actual role transitions are instead done by `start_toggling()`, so `set_cc()` semantics are easy to misread. CC handling returns `-EBUSY` while debouncing, which higher layers must tolerate.
- **Study notes:** Start-up configures interrupt enables, forces `EN_TRY_SNK`, configures software VCONN control, and sets exit-state thresholds. Polarity changes are intentionally delegated elsewhere (`phy-qcom-qmp.c` comment).
