# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_sysfs_ras_counters.c

Source group: `group-001242-76b45e148387`
Grouped report: `Docs/researches/groups/group-001242-76b45e148387_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_sysfs_ras_counters.c`
Purpose/role: exposes correctable/nonfatal/fatal RAS counters and a reset control under `qat_ras/`. Important symbols: `errors_{correctable,nonfatal,fatal}_show()`, `reset_error_counters_store()`, `adf_sysfs_start_ras()`, and `adf_sysfs_stop_ras()`.
Dependencies/integration: depends on `accel_dev->ras_errors` atomics and is started/stopped during device lifecycle. Risks/study notes: reset input validation is rigid (`count == 2` and first byte `'1'`), and counters are cleared both when the group is created and removed.
