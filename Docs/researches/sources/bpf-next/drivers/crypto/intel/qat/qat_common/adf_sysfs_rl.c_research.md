# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_sysfs_rl.c

Source group: `group-001242-76b45e148387`
Grouped report: `Docs/researches/groups/group-001242-76b45e148387_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_sysfs_rl.c`
Purpose/role: `qat_rl/` sysfs front-end for staging SLA parameters, querying remaining capacity, and executing add/update/remove/get operations. Important symbols: the `rl_services`/`rl_operations` string tables, per-attribute getters/setters, `sla_op_store()`, and `adf_sysfs_rl_add/rm()`.
Dependencies/integration: wraps the RL core APIs in `adf_rl.c` and stores staged state in `accel_dev->rate_limiting->user_input`. Risks/study notes: the interface is stateful across multiple sysfs files, so concurrent writers can interfere despite the RW semaphore; `ADD` hardcodes default parent and leaf type rather than taking those from sysfs.
