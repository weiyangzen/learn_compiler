# Research: sources/bpf-next/drivers/usb/typec/tcpm/qcom/qcom_pmic_typec_pdphy.h

Source group: `group-003462-e215f59fba29`
Grouped report: `Docs/researches/groups/group-003462-e215f59fba29_research.md`

## `sources/bpf-next/drivers/usb/typec/tcpm/qcom/qcom_pmic_typec_pdphy.h`
- **Purpose:** Resource and API declarations for Qualcomm PMIC PD PHY backends.
- **Key symbols/config:** Defines `PMIC_PDPHY_MAX_IRQS`, `pmic_typec_pdphy_irq_params`, and `pmic_typec_pdphy_resources`, plus probe prototypes and the exported `pm8150b_pdphy_res`.
- **Dependencies/integration:** Consumed by both the real PD PHY implementation and the stub.
- **Risks:** `irq_name` is mutable `char *`, though these are used as static strings in visible code.
- **Study notes:** The header makes the platform resource layout explicit: a fixed-size array of named IRQ descriptors.
