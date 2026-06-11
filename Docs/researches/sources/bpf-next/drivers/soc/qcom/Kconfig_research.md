# Research: sources/bpf-next/drivers/soc/qcom/Kconfig

Source group: `group-003290-6d674111fde8`
Grouped report: `Docs/researches/groups/group-003290-6d674111fde8_research.md`

## `sources/bpf-next/drivers/soc/qcom/Kconfig`
- Purpose: menu of Qualcomm SoC support drivers and helper libraries.
- Important symbols: broad set including `QCOM_AOSS_QMP`, `QCOM_COMMAND_DB`, `QCOM_GENI_SE`, `QCOM_LLCC`, `QCOM_PD_MAPPER`, `QCOM_RPMH`, `QCOM_SMEM`, `QCOM_SPM`, `QCOM_SOCINFO`, `QCOM_APR`, `QCOM_ICC_BWMON`, `QCOM_INLINE_CRYPTO_ENGINE`, `QCOM_UBWC_CONFIG`.
- Dependencies/integration: many entries are helper libraries selected by other drivers (`QCOM_MDT_LOADER`, `QCOM_PDR_MSG`, `QCOM_SMEM_STATE`), while others expose end-user/platform features. Select chains pull in SCM, QMI, AUX bus, debugfs, OF reserved memory, etc.
- Study notes: this menu mixes infrastructure libraries and concrete drivers; reading `Makefile` is necessary to see which configs build single objects versus multi-object composites.
