# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_sysfs_ras_counters.h

Source group: `group-001242-76b45e148387`
Grouped report: `Docs/researches/groups/group-001242-76b45e148387_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_sysfs_ras_counters.h`
Purpose/role: declarations and convenience macros for RAS counter atomics. Important symbols: `ADF_RAS_ERR_CTR_READ`, `ADF_RAS_ERR_CTR_CLEAR`, `ADF_RAS_ERR_CTR_INC`, plus the start/stop prototypes.
Dependencies/integration: used by RAS handling and sysfs code. Risks/study notes: `ADF_RAS_ERR_CTR_CLEAR` is a multi-statement macro with a loop variable, so usage must remain statement-safe.
