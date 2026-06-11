# Research: sources/bpf-next/drivers/usb/typec/tcpm/Kconfig

Source group: `group-003462-e215f59fba29`
Grouped report: `Docs/researches/groups/group-003462-e215f59fba29_research.md`

## `sources/bpf-next/drivers/usb/typec/tcpm/Kconfig`
- **Purpose:** Build-time configuration for TCPM core and its controller drivers.
- **Key symbols/config:** `TYPEC_TCPM` is the core tristate and selects `USB_ROLE_SWITCH` and `POWER_SUPPLY`. `TYPEC_TCPCI` gates TCPCI-based drivers. Other options enable specific controllers such as `TYPEC_FUSB302`, `TYPEC_WCOVE`, and `TYPEC_QCOM_PMIC`.
- **Dependencies/integration:** Expresses subsystem prerequisites like `USB`, `I2C`, `DRM`, Qualcomm architecture gating, and MFD dependencies for Mediatek/Intel parts.
- **Risks:** Feature visibility is fragmented behind nested `if TYPEC_TCPM` / `if TYPEC_TCPCI`; enabling a leaf driver without understanding parent symbols will fail.
- **Study notes:** `TYPEC_QCOM_PMIC` is the notable non-TCPCI TCPM backend in this subset.
