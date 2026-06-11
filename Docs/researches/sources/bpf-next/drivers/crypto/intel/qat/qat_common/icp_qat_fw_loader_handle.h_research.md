# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/icp_qat_fw_loader_handle.h

Source group: `group-001243-63e9f228e375`
Grouped report: `Docs/researches/groups/group-001243-63e9f228e375_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/icp_qat_fw_loader_handle.h`
Declares firmware loader state structures: AE state tracking, chip-specific loader metadata, MMIO base pointers, and DRAM descriptors. It is not executable logic itself but defines the in-memory control plane for microcode loading/authentication code elsewhere.

Important structs are `icp_qat_fw_loader_hal_handle`, `icp_qat_fw_loader_chip_info`, `icp_qat_fw_loader_handle`, and `icp_firml_dram_desc`. Study note: these structs mix hardware inventory, feature flags, and mapped CSR bases, so field correctness matters for loader portability across QAT generations.
