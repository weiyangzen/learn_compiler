# Research: sources/bpf-next/drivers/firmware/qcom/qcom_qseecom_uefisecapp.c

Source group: `group-001298-064c2c9fb726`
Grouped report: `Docs/researches/groups/group-001298-064c2c9fb726_research.md`

## `sources/bpf-next/drivers/firmware/qcom/qcom_qseecom_uefisecapp.c`
- Purpose: client driver for Qualcomm’s `uefisecapp`, translating Linux `efivar` operations into QSEECOM request/response buffers.
- Important symbols: packed request/response structs for `GET_VARIABLE`, `SET_VARIABLE`, `GET_NEXT_VARIABLE`, `QUERY_VARIABLE_INFO`; alignment helpers like `qcuefi_buf_align_fields()` and `__reqdata_offs()`; global singleton `__qcuefi`; exported `efivar_operations`.
- Dependencies/integration: depends on auxiliary `qseecom_client`, QSEECOM send primitive `qcom_qseecom_app_send()`, EFI core (`efivars_register()`), and `qcom_tzmem` pools because request/response buffers must be TrustZone-shareable and, per comments, sometimes contiguous in one DMA block.
- Behavior: builds tightly packed/aligned command buffers, validates names/sizes, maps uefisecapp status to EFI status, and registers itself as the system efivar backend once probed.
- Risks: this is ABI-sensitive reverse-engineered code. Alignment, contiguous allocation, and exact command IDs/field sizes matter. The single global `__qcuefi` means only one active backend is supported. Errors frequently collapse to `EFI_DEVICE_ERROR`.
- Study notes: the comments around alignment and combined request/response allocation are the key to understanding why the buffer-building macros dominate the file.
