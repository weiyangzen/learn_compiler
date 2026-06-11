# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_rl.h

Source group: `group-001242-76b45e148387`
Grouped report: `Docs/researches/groups/group-001242-76b45e148387_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_rl.h`
Purpose/role: public RL constants, SLA input/output types, in-memory RL tree structures, and lifecycle/calculation APIs. Important symbols: `RL_*_MAX`, `struct adf_rl_sla_input_data`, `struct adf_rl_hw_data`, `struct adf_rl`, `struct rl_sla`, and the public add/update/get/remove/calculation prototypes.
Dependencies/integration: used by RL core, admin-message builder, and sysfs interface. Risks/study notes: CIR/PIR are expressed in a permille-style scale relative to per-service device capacity, so callers must not treat them as absolute bandwidth values.
