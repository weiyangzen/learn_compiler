# Research: sources/bpf-next/fs/ubifs/commit.c

Source group: `group-003674-51232196758d`
Grouped report: `Docs/researches/groups/group-003674-51232196758d_research.md`

## `sources/bpf-next/fs/ubifs/commit.c`
- Purpose: orchestrates UBIFS commit state machine and background commit thread.
- Important symbols: `nothing_to_commit()` checks dirty TNC/LPT state under `commit_sem`; `do_commit()` performs commit start/end sequencing across journal heads, GC, log, TNC, LPT, orphan area, and master node update; `ubifs_bg_thread()` handles deferred write-buffer sync and background commits; `ubifs_run_commit()` either waits for or executes a required commit; `ubifs_commit_required()` / `ubifs_request_bg_commit()` manipulate `cmt_state`.
- Dependencies: commit semaphore, commit state lock/waitqueue, kthread/freezer infrastructure, and many UBIFS submodules (`log`, `tnc`, `lpt`, `orphan`, `gc`).
- Integration role: serializes persistence of journaled changes into the on-flash index/master structures while allowing a two-phase low-latency design: short exclusive “commit start”, longer unlocked “commit end”.
- Risks: state machine correctness is critical. Transitions among `COMMIT_RESTING`, `BACKGROUND`, `REQUIRED`, `RUNNING_*`, `BROKEN` must not miss wakeups or double-run commits. Failures force read-only mode.
- Study notes: the major concept is commit splitting: exclusive identification/prep first, bulk I/O later. The debug-only old-index verification path documents the invariant that the previous committed index must remain intact until the new one is durable.
