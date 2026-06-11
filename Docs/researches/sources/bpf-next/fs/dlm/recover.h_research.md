# Research: sources/bpf-next/fs/dlm/recover.h

Source group: `group-003561-5d36c1d0d020`
Grouped report: `Docs/researches/groups/group-003561-5d36c1d0d020_research.md`

## `sources/bpf-next/fs/dlm/recover.h`
- Purpose: exports recovery waits and reconstruction primitives.
- Important symbols: status setters/getters, barrier wait helpers, master/lock recovery, `dlm_recovered_lock()`, `dlm_recover_rsbs()`, inactive purge.
- Dependencies: opaque `struct dlm_ls`, `struct dlm_rcom`, `struct dlm_rsb`.
- Integration role: used by `recoverd`, `rcom`, and lock processing.
- Risks: none in-file; callers must obey recovery-thread assumptions, especially for `dlm_wait_function()`.
- Study notes: header exposes both coarse phase waits and fine-grained per-reply completion hooks.
