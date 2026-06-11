# Research: sources/bpf-next/drivers/accel/amdxdna/aie2_pci.c

Source group: `group-000977-057a1d9d1ad2`
Grouped report: `Docs/researches/groups/group-000977-057a1d9d1ad2_research.md`

## `sources/bpf-next/drivers/accel/amdxdna/aie2_pci.c`
- Purpose: main AIE2/AMD XDNA device implementation for bring-up, suspend/resume, ioctl-backed queries/state changes, firmware mailbox startup, and registration of `aie2_ops`.
- Key symbols/config: `aie2_max_col` module param caps usable columns; `npu_fw[]` selects firmware filenames; `mgmt_mbox_chann_info` describes firmware-populated SRAM mailbox metadata; `aie2_check_protocol()` gates features via `fw_feature_tbl`; `aie2_hw_start()/aie2_hw_stop()` own PCI enablement, mailbox, SMU, PSP, PM, async events, and firmware query flow.
- Dependencies/integration: calls into PSP (`aie2_psp_*`), SMU (`aie2_smu_*`), PM (`aie2_pm_*`), mailbox (`xdna_mailbox_*`), firmware messaging (`aie2_query_*`, `aie2_set_runtime_cfg`, `aie2_create_context`), hwctx code, GEM BO usage query, and DRM runtime PM wrappers in `amdxdna_pm.*`.
- Risks/study notes: startup teardown paths are complex and partially asymmetrical (`aie2_hw_start()` allocates `mgmt_chann`, but stop frees mailbox device without explicitly freeing the channel object); protocol/feature filtering depends on `bitmap_subset()` usage that merits re-check; many user copies trust caller-provided buffer sizes and mutate `args->buffer_size` in place, so ABI review should focus on size/accounting behavior.
