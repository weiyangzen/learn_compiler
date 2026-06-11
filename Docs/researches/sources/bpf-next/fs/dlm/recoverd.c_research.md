# Research: sources/bpf-next/fs/dlm/recoverd.c

Source group: `group-003561-5d36c1d0d020`
Grouped report: `Docs/researches/groups/group-003561-5d36c1d0d020_research.md`

## `sources/bpf-next/fs/dlm/recoverd.c`
- Purpose: recovery daemon thread orchestration for a lockspace.
- Important symbols: `ls_recover()`, `do_ls_recovery()`, kthread entry `dlm_recoverd()`, start/stop/suspend/resume helpers, root/master list snapshot builders.
- Dependencies: membership, directory, AST callback suspension, recovery core, requestqueue draining, lock waiters, lowcomms-facing membership changes.
- Integration role: serializes the full recovery pipeline, controls `ls_in_recovery`, toggles `LSFL_RUNNING`/`LSFL_RECOVER_LOCK`, and re-enables message processing only after barriers and queue draining finish.
- Risks: recovery sequencing is highly stateful; errors after partial progress can leave work to the next iteration; list snapshots hold RSB references and must always be released on failure paths.
- Study notes: `enable_locking()` intentionally suspends recv while clearing recovery lock and resuming timers to avoid requestqueue races.
