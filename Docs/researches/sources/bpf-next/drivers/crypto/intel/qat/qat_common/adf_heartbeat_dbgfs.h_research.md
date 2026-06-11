# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_heartbeat_dbgfs.h

Source group: `group-001242-76b45e148387`
Grouped report: `Docs/researches/groups/group-001242-76b45e148387_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_heartbeat_dbgfs.h`
Purpose/role: declarations for heartbeat debugfs add/remove helpers. Important symbols: `adf_heartbeat_dbgfs_add()` and `adf_heartbeat_dbgfs_rm()`.
Dependencies/integration: called by debugfs setup/teardown code elsewhere in the QAT common layer. Risks/study notes: no logic; useful mainly as the boundary between generic heartbeat code and debugfs exposure.
