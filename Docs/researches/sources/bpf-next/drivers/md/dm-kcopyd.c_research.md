# Research: sources/bpf-next/drivers/md/dm-kcopyd.c

Source group: `group-002079-073ab4711043`
Grouped report: `Docs/researches/groups/group-002079-073ab4711043_research.md`

## `sources/bpf-next/drivers/md/dm-kcopyd.c`
- Purpose: asynchronous block-copy/zero engine used by DM targets, with page pooling, throttling, optional write-sequential handling for zoned devices, and callback-based completion.
- Important symbols/configuration:
  - Client state: `struct dm_kcopyd_client`.
  - Job representation: `struct kcopyd_job`; supports master/sub-job splitting.
  - Tunables: `kcopyd_subjob_size_kb`, `SPLIT_COUNT`, `MIN_JOBS`.
  - Work queues/lists: `callback_jobs`, `complete_jobs`, `io_jobs`, `pages_jobs`.
  - Public API: `dm_kcopyd_client_create/destroy/flush`, `dm_kcopyd_copy`, `dm_kcopyd_zero`, `dm_kcopyd_prepare_callback`, `dm_kcopyd_do_callback`.
- Dependencies:
  - `dm-io` for actual reads/writes, workqueues, mempools, pages, zoned block-device checks.
- Integration role:
  - Shared copier service for higher-level DM targets that need background copies or zeroing.
  - Splits large copies into bounded sub-jobs, stages read-to-page then write-to-dest fanout, and serializes callbacks through the worker.
- Risks:
  - Sequential-write mode for zoned devices depends on `write_offset` ordering across split sub-jobs.
  - Page pressure handling is deliberate but complex: jobs can stall on reserved-page availability.
  - Error propagation differs for read vs write and is affected by `DM_KCOPYD_IGNORE_ERROR`.
- Study notes:
  - Main execution pipeline: `dm_kcopyd_copy()` -> `dispatch_job()` / `split_job()` -> worker `do_work()` -> `run_pages_job()` / `run_io_job()` -> `complete_io()` -> `run_complete_job()`.
  - `from == NULL` switches behavior from copy to zeroing, preferring `REQ_OP_WRITE_ZEROES` if every destination supports it.
  - Throttling is time-based and shared through `struct dm_kcopyd_throttle`, not queue-depth-based.
