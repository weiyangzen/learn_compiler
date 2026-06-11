# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_gen2_pfvf.h

Source group: `group-001241-67a585214380`
Grouped report: `Docs/researches/groups/group-001241-67a585214380_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_gen2_pfvf.h`
Purpose: declares Gen2 PF/VF ops initialization and key ERRSOU/ERRMSK offsets. Important symbols: `ADF_GEN2_ERRSOU3/5`, `ADF_GEN2_ERRMSK3/5`, plus conditional inline fallbacks when `CONFIG_PCI_IOV` is disabled. Dependencies: `adf_accel_devices.h`, `adf_common_drv.h`, and `struct adf_pfvf_ops`. Integration role: compile-time gate between real SR-IOV comms and a disabled stub. Risks/study notes: only `enable_comms` is stubbed in the non-IOV path, so callers must tolerate partially uninitialized ops if they bypass the intended init flow.
