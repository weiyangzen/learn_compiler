# Research: sources/bpf-next/drivers/firmware/qcom/Kconfig

Source group: `group-001298-064c2c9fb726`
Grouped report: `Docs/researches/groups/group-001298-064c2c9fb726_research.md`

## `sources/bpf-next/drivers/firmware/qcom/Kconfig`
- Purpose: Kconfig surface for Qualcomm firmware drivers: SCM, TZ memory allocator, and QSEECOM/UEFI secure app support.
- Important options: `QCOM_SCM`, `QCOM_TZMEM`, allocator choice `QCOM_TZMEM_MODE_GENERIC` vs `QCOM_TZMEM_MODE_SHMBRIDGE`, `QCOM_QSEECOM`, `QCOM_QSEECOM_UEFISECAPP`.
- Dependencies: `QCOM_SCM` selects `QCOM_TZMEM`; `QCOM_TZMEM` selects `GENERIC_ALLOCATOR`; QSEECOM requires built-in `QCOM_SCM=y`; UEFI secure app client also depends on `EFI`.
- Integration role: allocator mode changes ABI expectations for buffers passed into TrustZone; SHM Bridge mode explicitly requires TZMem-backed buffers for all TrustZone-facing buffers.
- Risks: the help text makes allocator mode semantically significant, not just an implementation choice; enabling QSEECOM without matching firmware/app support only yields probe-time no-op behavior from code.
