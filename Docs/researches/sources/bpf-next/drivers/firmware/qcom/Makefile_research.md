# Research: sources/bpf-next/drivers/firmware/qcom/Makefile

Source group: `group-001298-064c2c9fb726`
Grouped report: `Docs/researches/groups/group-001298-064c2c9fb726_research.md`

## `sources/bpf-next/drivers/firmware/qcom/Makefile`
- Purpose: build wiring for Qualcomm firmware drivers.
- Important mappings: `qcom-scm-objs := qcom_scm.o qcom_scm-smc.o qcom_scm-legacy.o`; separate modules/objects for `qcom_tzmem`, `qcom_qseecom`, and `qcom_qseecom_uefisecapp`.
- Integration role: `qcom_scm` is a composite object spanning generic API plus both SMC conventions; QSEECOM pieces are layered on top rather than merged into SCM build products.
- Study notes: object split reflects architecture boundaries clearly: transport (`qcom_scm-smc.c`, `qcom_scm-legacy.c`), API/orchestration (`qcom_scm.c`), allocator (`qcom_tzmem.c`), and client drivers.
