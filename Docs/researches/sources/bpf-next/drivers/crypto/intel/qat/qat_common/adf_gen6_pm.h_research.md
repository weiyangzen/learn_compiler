# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_gen6_pm.h

Source group: `group-001241-67a585214380`
Grouped report: `Docs/researches/groups/group-001241-67a585214380_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_gen6_pm.h`
Purpose: declares Gen6 PM offsets, masks, defaults, and optional debugfs hook. Important symbols: PM poll constants, `ADF_GEN6_PM_STATUS/INTERRUPT`, PM source bit, field masks for status/fuse/fw-init/SSM state, and `adf_gen6_init_dev_pm_data()`. Dependencies: Linux bit/time headers and `struct adf_accel_dev`. Integration role: shared PM register contract for Gen6 debugfs and runtime PM code in other files. Risks/study notes: this subset only shows debugfs consumption, not active PM interrupt handling logic.
