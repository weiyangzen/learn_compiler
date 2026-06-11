# Research: sources/bpf-next/drivers/usb/typec/tcpm/qcom/qcom_pmic_typec_port.h

Source group: `group-003462-e215f59fba29`
Grouped report: `Docs/researches/groups/group-003462-e215f59fba29_research.md`

## `sources/bpf-next/drivers/usb/typec/tcpm/qcom/qcom_pmic_typec_port.h`
- **Purpose:** Resource declaration header for the Qualcomm PMIC Type-C port block.
- **Key symbols/config:** Defines `PMIC_TYPEC_MAX_IRQS`, `pmic_typec_port_irq_params`, `pmic_typec_port_resources`, and the `pm8150b_port_res` export.
- **Dependencies/integration:** Used by the top-level Qualcomm PMIC driver and the port backend.
- **Risks:** Like the PD PHY header, it exposes IRQ-name/resource layout directly as C data.
- **Study notes:** This header is mostly static metadata shape plus the probe prototype.
