# Research: sources/bpf-next/drivers/usb/typec/tcpm/qcom/qcom_pmic_typec.h

Source group: `group-003462-e215f59fba29`
Grouped report: `Docs/researches/groups/group-003462-e215f59fba29_research.md`

## `sources/bpf-next/drivers/usb/typec/tcpm/qcom/qcom_pmic_typec.h`
- **Purpose:** Shared internal state for the Qualcomm PMIC TCPM implementation.
- **Key symbols/config:** `struct pmic_typec` owns the exported `tcpc_dev`, bound `tcpm_port`, pointers to port/PDPHY subobjects, and function pointers for `*_start`/`*_stop`.
- **Dependencies/integration:** Used as the glue object passed through all Qualcomm PMIC TCPM layers.
- **Risks:** The whole implementation depends on correctly populating callback pointers during sub-probe.
- **Study notes:** `tcpc_to_tcpm()` is the central downcast used by callback implementations.
