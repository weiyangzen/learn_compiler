# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_gen4_vf_mig.h

Source group: `group-001241-67a585214380`
Grouped report: `Docs/researches/groups/group-001241-67a585214380_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_gen4_vf_mig.h`
Purpose: exposes the Gen4 VF migration ops initializer. Important symbols: `adf_gen4_init_vf_mig_ops(struct qat_migdev_ops *)`. Dependencies: `adf_accel_devices.h`. Integration role: lets PF-side migration framework plug in Gen4-specific device operations. Risks/study notes: no policy here; all complexity is in the `.c`.
