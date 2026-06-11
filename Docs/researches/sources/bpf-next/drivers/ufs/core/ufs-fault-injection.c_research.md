# Research: sources/bpf-next/drivers/ufs/core/ufs-fault-injection.c

Source group: `group-003394-28fb31d78547`
Grouped report: `Docs/researches/groups/group-003394-28fb31d78547_research.md`

## `sources/bpf-next/drivers/ufs/core/ufs-fault-injection.c`
- Purpose: exposes fault-injection controls for UFS error-handler triggering and completion timeout simulation.
- Important symbols: module params `trigger_eh` and `timeout`; per-feature `DECLARE_FAULT_ATTR`; `ufs_fault_inject_hba_init()` copies global fault attributes into each HBA and optionally creates debugfs nodes; `ufs_trigger_eh()` / `ufs_fail_completion()` consult `should_fail()`.
- Dependencies: generic kernel fault-injection framework, module-param callbacks, optional `CONFIG_FAULT_INJECTION_DEBUG_FS`, and `hba->debugfs_root`.
- Integration role: bridges global kernel fault-injection configuration into per-HBA state so runtime I/O paths can ask whether to fail.
- Risks: attributes are seeded from global statics, so different HBAs share initial policy; malformed parameter strings are rejected by `setup_fault_attr()`; debugfs nodes only exist with extra config.
