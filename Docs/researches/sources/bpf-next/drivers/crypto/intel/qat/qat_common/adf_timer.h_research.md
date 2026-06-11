# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_timer.h

Source group: `group-001242-76b45e148387`
Grouped report: `Docs/researches/groups/group-001242-76b45e148387_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_timer.h`
Purpose/role: timer context definition and start/stop declarations. Important symbols: `struct adf_timer` with `delayed_work` and `initial_ktime`.
Dependencies/integration: used by timer implementation and by code that checks whether the common timer is active. Risks/study notes: declarative only.
