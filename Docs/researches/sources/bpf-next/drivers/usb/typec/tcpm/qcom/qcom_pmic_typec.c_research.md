# Research: sources/bpf-next/drivers/usb/typec/tcpm/qcom/qcom_pmic_typec.c

Source group: `group-003462-e215f59fba29`
Grouped report: `Docs/researches/groups/group-003462-e215f59fba29_research.md`

## `sources/bpf-next/drivers/usb/typec/tcpm/qcom/qcom_pmic_typec.c`
- **Purpose:** Top-level platform driver that composes Qualcomm PMIC Type-C port logic and optional PD PHY into one `tcpc_dev` for TCPM.
- **Key symbols/config:** `struct pmic_typec_resources` selects platform-specific `port_res` and optional `pdphy_res`. Probe fetches parent regmap, reads per-block base addresses from the `reg` property, initializes port and PDPHY sub-blocks, creates a DP HPD bridge from the connector node, registers with TCPM, then starts port and PDPHY backends.
- **Dependencies/integration:** Integrates subdrivers from `qcom_pmic_typec_port.*` and `qcom_pmic_typec_pdphy.*`, depends on `drm_dp_hpd_bridge`, `tcpm_register_port()`, and firmware child node `"connector"`.
- **Risks:** Start/stop ordering matters: probe registers the TCPM port before calling `port_start` and `pdphy_start`, and error paths unwind these in stages. Devices without a PD PHY rely on stub behavior, so PD support is effectively emulated as success/no-op.
- **Study notes:** `pm8150b` uses both port and PD PHY resources; `pmi632` uses only the port block.
