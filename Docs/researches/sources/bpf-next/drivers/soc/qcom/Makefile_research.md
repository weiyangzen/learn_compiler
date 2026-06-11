# Research: sources/bpf-next/drivers/soc/qcom/Makefile

Source group: `group-003290-6d674111fde8`
Grouped report: `Docs/researches/groups/group-003290-6d674111fde8_research.md`

## `sources/bpf-next/drivers/soc/qcom/Makefile`
- Purpose: build map for Qualcomm SoC drivers and helper libraries.
- Important symbols: composite objects like `qcom_rpmh-y := rpmh-rsc.o rpmh.o`, `qmi_helpers-y := qmi_encdec.o qmi_interface.o`, and per-object extra include paths for some files.
- Dependencies/integration: directly mirrors Kconfig, with both standalone platform drivers and internal support libraries built from the same subtree.
- Study notes: `qcom_ice.o` is built from `ice.o`; `QCOM_INLINE_CRYPTO_ENGINE` is library-style support, not a user-visible platform driver only.
