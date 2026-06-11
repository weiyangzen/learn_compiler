# Research: sources/bpf-next/drivers/usb/typec/tcpm/qcom/Makefile

Source group: `group-003462-e215f59fba29`
Grouped report: `Docs/researches/groups/group-003462-e215f59fba29_research.md`

## `sources/bpf-next/drivers/usb/typec/tcpm/qcom/Makefile`
- **Purpose:** Build rules for Qualcomm PMIC TCPM support.
- **Key symbols/config:** Builds `qcom_pmic_tcpm.o` from `qcom_pmic_typec.o`, `qcom_pmic_typec_port.o`, `qcom_pmic_typec_pdphy.o`, and `qcom_pmic_typec_pdphy_stub.o`.
- **Dependencies/integration:** Enabled only under `CONFIG_TYPEC_QCOM_PMIC` from the parent Makefile/Kconfig.
- **Risks:** The stub PDPHY is always linked in, so runtime capability depends on compatible/match data rather than build-time separation.
- **Study notes:** This submodule is split cleanly into top-level orchestration, port-side CC/VBUS handling, and PD PHY handling.
