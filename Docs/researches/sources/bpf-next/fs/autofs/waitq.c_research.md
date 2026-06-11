# Research: sources/bpf-next/fs/autofs/waitq.c

Source group: `group-003527-f9383563b8be`
Grouped report: `Docs/researches/groups/group-003527-f9383563b8be_research.md`

## `sources/bpf-next/fs/autofs/waitq.c`
- Purpose: daemon request queueing, notification, and completion for autofs mount/expire events.
- Key symbols: `autofs_catatonic_mode()`, `autofs_write()`, `autofs_notify_daemon()`, `autofs_wait()`, `autofs_wait_release()`, `validate_request()`, static `autofs_next_wait_queue`.
- Dependencies/integration: serializes through `sbi->wq_mutex` and `pipe_mutex`, writes protocol v4/v5 packets to the daemon pipe, and interacts with per-dentry state flags like `AUTOFS_INF_PENDING`/`EXPIRING`.
- Risks/study notes: careful lifetime handling around `wq->wait_ctr`, `wq->name.name`, and mutex drop/reacquire paths is central; failure on daemon pipe write can force catatonic mode, so pipe correctness is a single-point failure.
