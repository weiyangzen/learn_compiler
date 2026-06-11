# Research: sources/bpf-next/drivers/usb/typec/tcpm/Makefile

Source group: `group-003462-e215f59fba29`
Grouped report: `Docs/researches/groups/group-003462-e215f59fba29_research.md`

## `sources/bpf-next/drivers/usb/typec/tcpm/Makefile`
- **Purpose:** Maps Kconfig selections to object files for TCPM-related drivers.
- **Key symbols/config:** `tcpm.o` is built from `CONFIG_TYPEC_TCPM`; `tcpci.o` from `CONFIG_TYPEC_TCPCI`; various chip-specific objects are added conditionally. `tcpci_maxim` is a composite object built from `tcpci_maxim_core.o` plus `maxim_contaminant.o`.
- **Dependencies/integration:** Also delegates Qualcomm PMIC support to the `qcom/` subdirectory when `CONFIG_TYPEC_QCOM_PMIC` is enabled.
- **Risks:** Object composition matters for symbol visibility; e.g. Maxim contaminant support is not standalone.
- **Study notes:** This file is the top-level build graph for the TCPM portion of the subset.
