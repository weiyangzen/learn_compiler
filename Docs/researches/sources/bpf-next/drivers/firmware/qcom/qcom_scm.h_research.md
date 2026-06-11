# Research: sources/bpf-next/drivers/firmware/qcom/qcom_scm.h

Source group: `group-001298-064c2c9fb726`
Grouped report: `Docs/researches/groups/group-001298-064c2c9fb726_research.md`

## `sources/bpf-next/drivers/firmware/qcom/qcom_scm.h`
- Purpose: internal Qualcomm SCM transport/API header shared by the driver split.
- Important symbols: `enum qcom_scm_convention`, `struct qcom_scm_desc`, `struct qcom_scm_res`, `QCOM_SCM_ARGS(...)` encoding macro, service/command ID constants, error constants, `qcom_scm_remap_error()`.
- Dependencies/integration: bridges `qcom_scm.c`, `qcom_scm-smc.c`, `qcom_scm-legacy.c`, and `qcom_tzmem.c`; exposes transport entry points and waitqueue helpers.
- ABI role: `qcom_scm_desc` is the canonical call descriptor; `arginfo` packs argument count and per-argument direction/type metadata into the SMCCC encoding consumed by firmware.
- Risks: service/command IDs and `arginfo` encodings are ABI-critical. Mislabeling RO/RW/VAL or wrong argument count would corrupt secure calls.
