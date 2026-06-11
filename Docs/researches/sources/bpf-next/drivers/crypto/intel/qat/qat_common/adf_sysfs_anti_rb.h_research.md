# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_sysfs_anti_rb.h

Source group: `group-001242-76b45e148387`
Grouped report: `Docs/researches/groups/group-001242-76b45e148387_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_sysfs_anti_rb.h`
Purpose/role: declarations for anti-rollback sysfs group management. Important symbols: `adf_sysfs_start_arb()` and `adf_sysfs_stop_arb()`.
Dependencies/integration: called from the main device start/stop path. Risks/study notes: naming uses `arb` for anti-rollback, so callers must not confuse it with the hardware arbiter subsystem.
