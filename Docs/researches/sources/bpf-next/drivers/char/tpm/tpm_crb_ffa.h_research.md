# Research: sources/bpf-next/drivers/char/tpm/tpm_crb_ffa.h

Source group: `group-001089-b3689be9da4c`
Grouped report: `Docs/researches/groups/group-001089-b3689be9da4c_research.md`

## `sources/bpf-next/drivers/char/tpm/tpm_crb_ffa.h`
Purpose: tiny public interface for CRB-over-FF-A helpers used by the CRB path. Important symbols: `tpm_crb_ffa_init()`, `tpm_crb_ffa_start()`, and request-type constants `CRB_FFA_START_TYPE_COMMAND` / `CRB_FFA_START_TYPE_LOCALITY_REQUEST`. Dependencies/integration: compile-time behavior hinges on `CONFIG_TCG_ARM_CRB_FFA` and `IS_REACHABLE`; stubbed inline no-op versions are provided when unreachable. Risks/study notes: stub functions return success, so callers must tolerate “feature absent but API succeeded” semantics unless guarded elsewhere.
