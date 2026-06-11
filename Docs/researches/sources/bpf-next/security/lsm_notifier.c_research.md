# Research: sources/bpf-next/security/lsm_notifier.c

Source group: `group-004198-f41009c5677a`
Grouped report: `Docs/researches/groups/group-004198-f41009c5677a_research.md`

## `sources/bpf-next/security/lsm_notifier.c`
Purpose: implements a blocking notifier chain for LSM lifecycle events. Important symbols: `blocking_lsm_notifier_chain`, `call_blocking_lsm_notifier()`, `register_blocking_lsm_notifier()`, and `unregister_blocking_lsm_notifier()`. Dependencies: notifier and security headers. Integration role: used by the LSM framework (`lsm_init.c`) to announce `LSM_STARTED_ALL` after late init. Risks/study notes: simple wrapper code; usefulness depends on external subscribers not shown here.
