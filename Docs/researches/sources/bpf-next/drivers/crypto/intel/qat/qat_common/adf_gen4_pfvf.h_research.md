# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_gen4_pfvf.h

Source group: `group-001241-67a585214380`
Grouped report: `Docs/researches/groups/group-001241-67a585214380_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_gen4_pfvf.h`
Purpose: declaration wrapper for Gen4 PF/VF ops init with non-IOV fallback. Important symbols: `adf_gen4_init_pf_pfvf_ops()`, or inline stub setting `enable_comms = adf_pfvf_comms_disabled`. Dependencies: `adf_accel_devices.h`, `adf_common_drv.h`. Integration role: compile-time bridge between SR-IOV-capable and SR-IOV-disabled builds. Risks/study notes: header only exposes PF-side init in this subset; VF-side init is not declared here.
