# Research: sources/bpf-next/fs/dlm/recover.c

Source group: `group-003561-5d36c1d0d020`
Grouped report: `Docs/researches/groups/group-003561-5d36c1d0d020_research.md`

## `sources/bpf-next/fs/dlm/recover.c`
- Purpose: implements recovery waits/barriers, remastering, lock copy replay, LVB repair, conversion cleanup, and inactive-resource cleanup.
- Important symbols: `dlm_wait_function()`, `dlm_recover_members_wait()`, `dlm_recover_masters()`, `dlm_recover_locks()`, `dlm_recovered_lock()`, `dlm_recover_rsbs()`, `dlm_clear_inactive()`.
- Dependencies: `rcom` for status/lookups/lock copies, membership helpers, directory logic, lock/resource internals, `lowcomms` only indirectly via recovery flows.
- Integration role: recovery engine beneath `recoverd`: tracks outstanding master lookups with an xarray, tracks outstanding lock-copy replies with `recover_list`, and finalizes master-side RSB state after the barrier.
- Risks: many paths rely on precise flag transitions (`RSB_NEW_MASTER`, `RSB_NEW_MASTER2`, `RSB_RECOVER_*`); recovery aborts must clear xarray/list state correctly to avoid leaked holds; LVB selection rules are subtle and mode-dependent.
- Study notes: there are two distinct outstanding-work trackers: xarray for master lookup replies keyed by `res_id`, and list-based tracking for lock-copy reply counts.
