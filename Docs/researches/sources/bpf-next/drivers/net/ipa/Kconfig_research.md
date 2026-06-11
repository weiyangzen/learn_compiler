# Research: sources/bpf-next/drivers/net/ipa/Kconfig

Source group: `group-002683-4b61182fb545`
Grouped report: `Docs/researches/groups/group-002683-4b61182fb545_research.md`

## `sources/bpf-next/drivers/net/ipa/Kconfig`
- Purpose: Kconfig entry for Qualcomm IPA support.
- Important symbols/config: `CONFIG_QCOM_IPA` is tristate; depends on networking, Qualcomm shared-memory/remoteproc/AOSS QMP/interconnect support, and selects `QCOM_MDT_LOADER`, `QCOM_SCM`, and `QCOM_QMI_HELPERS`.
- Dependencies/integration: Ties the IPA driver into the Qualcomm platform stack and documents that its built-in/module state must match `QCOM_Q6V5_COMMON`.
- Risks/study notes: This file is the build-time contract; dependency mismatches or unmet Qualcomm support blocks the entire IPA subtree regardless of source correctness.
