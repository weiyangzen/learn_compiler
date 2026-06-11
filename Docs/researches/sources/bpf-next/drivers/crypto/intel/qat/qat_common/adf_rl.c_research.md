# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_rl.c

Source group: `group-001242-76b45e148387`
Grouped report: `Docs/researches/groups/group-001242-76b45e148387_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_rl.c`
Purpose/role: full rate-limiting subsystem for SLA creation/update/removal, tree topology management (`root`/`cluster`/`leaf`), budget accounting, ring-pair assignment, and lifecycle hooks. Important symbols: `validate_user_input()`, `find_parent()`, `prepare_rp_ids()`, `assign_*()`, `is_enough_budget()`, `update_budget()`, `add_update_sla()`, `initialize_default_nodes()`, `adf_rl_{init,start,stop,exit}()`, and the throughput/token calculators.
Dependencies/integration: depends on hardware RL data, admin RL commands, sysfs RL interface, ring-to-service mapping, and device clock/slice counts. Risks/study notes: node-ID allocation is hardcoded to a specific service/topology scheme, budget accounting is stateful and hierarchical, and `adf_rl_stop()` only frees host-side SLA objects while hardware cleanup is expected via broader device shutdown/reset flow.
