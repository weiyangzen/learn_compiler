# Research: sources/bpf-next/drivers/tee/qcomtee/Kconfig

Source group: `group-003361-3d2d3f733ffd`
Grouped report: `Docs/researches/groups/group-003361-3d2d3f733ffd_research.md`

## `sources/bpf-next/drivers/tee/qcomtee/Kconfig`
- Purpose/integration: Build-time switch for Qualcomm TEE support.
- Key symbols/risks/study notes: `CONFIG_QCOMTEE` depends on Qualcomm arch or `COMPILE_TEST`, forbids big-endian, and selects `QCOM_SCM` plus `QCOM_TZMEM_MODE_SHMBRIDGE`. This shows the transport is SCM-based and expects a specific TZ memory-sharing mode.
