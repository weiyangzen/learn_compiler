# Research: sources/bpf-next/drivers/md/raid5-log.h

Source group: `group-002096-5a168fcfb524`
Grouped report: `Docs/researches/groups/group-002096-5a168fcfb524_research.md`

## `sources/bpf-next/drivers/md/raid5-log.h`
- Purpose: public internal interface between RAID5 core and the journal/cache or PPL backends.
- Declares lifecycle, write, flush, quiesce, error, cache, reclaim, and recovery-entry functions for the r5l journal (`r5l_*`, `r5c_*`) plus the alternative PPL backend (`ppl_*`).
- Key integration helpers are the inline dispatchers: `log_stripe()`, `log_stripe_write_finished()`, `log_write_stripe_run()`, `log_flush_stripe_to_raid()`, `log_handle_flush_request()`, `log_quiesce()`, `log_exit()`, `log_init()`, and `log_modify()`. These centralize backend selection between journal, PPL, or none.
- `raid5_has_log()` and `raid5_has_ppl()` are flag checks on `mddev->flags`; the rest of the RAID5 code can stay mostly backend-agnostic by calling the inline wrappers.
- Behavioral detail: `log_stripe()` explicitly distinguishes caching phase (`STRIPE_R5C_CACHING` + `STRIPE_LOG_TRAPPED`) from writing-out phase, and short-circuits on `waiting_extra_page`.
- Dependencies/integration: requires `struct r5conf`, `struct stripe_head`, `struct stripe_head_state`, `struct md_rdev`, `struct md_sysfs_entry`, and the RAID5 stripe state bits defined elsewhere.
- Risks/study notes: this header is the policy switchboard. The inline helpers encode when journal caching is allowed versus when parity logging or normal handling should run, so changes here affect the whole RAID5 write path even though the file is small.
