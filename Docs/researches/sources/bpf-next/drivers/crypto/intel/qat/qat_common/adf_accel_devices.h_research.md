# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_accel_devices.h

Source group: `group-001240-41cdf75641ea`
Grouped report: `Docs/researches/groups/group-001240-41cdf75641ea_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_accel_devices.h`
Central data model header for the QAT subsystem. It defines device names/PCI IDs, capability enums, fuse indexes, BAR/IRQ/MSI-X structs, the large `struct adf_hw_device_data` callback table, `struct adf_accel_dev`, PF/VF state unions, helper macros (`GET_HW_DATA`, `GET_DEV`, CSR accessors), and inline BAR-base accessors. Nearly every source here depends on it; it is the ABI between per-family hw-data code and the common core. Risks/study notes: `adf_hw_device_data` is the real hardware abstraction boundary; many behaviors depend on callbacks being populated correctly, so missing function pointers become latent runtime faults.
