# Research: sources/bpf-next/io_uring/sqpoll.c

Source group: `group-003895-fec2b9991660`
Grouped report: `Docs/researches/groups/group-003895-fec2b9991660_research.md`

## `sources/bpf-next/io_uring/sqpoll.c`
- Purpose: submission-queue polling thread implementation and shared-SQPOLL attachment logic.
- Important symbols: `struct io_sq_data` lifecycle helpers (`io_sq_thread_park`, `unpark`, `stop`, `io_put_sq_data`), attach/get helpers, worker loop `io_sq_thread()`, per-ctx submission helper `__io_sq_thread()`, task_work draining `io_sq_tw()`, and creation/affinity APIs.
- Dependencies/integration: coordinates with `tctx.c` for task contexts, `wait`/`napi`/`cancel`/`io_submit_sqes`, and registration paths that may park the SQ thread during resize or worker-limit changes.
- Risks/study notes: parking/unparking uses both `state` bits and `park_pending`; the thread may service multiple rings, so fairness caps and wakeup-flag management matter; attach path enforces same `tgid`.
