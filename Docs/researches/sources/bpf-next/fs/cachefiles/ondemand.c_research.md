# Research: sources/bpf-next/fs/cachefiles/ondemand.c

Source group: `group-003551-b237bf66ab3b`
Grouped report: `Docs/researches/groups/group-003551-b237bf66ab3b_research.md`

## `sources/bpf-next/fs/cachefiles/ondemand.c`
- **Purpose:** Implements on-demand mode where userspace handles cache misses and gets per-object anonymous fds for population.
- **Important symbols:** anon-fd ops `cachefiles_ondemand_fd_*`, daemon commands `cachefiles_ondemand_copen()` and `cachefiles_ondemand_restore()`, request queue helpers `cachefiles_ondemand_send_req()`, `cachefiles_ondemand_daemon_read()`, `cachefiles_ondemand_get_fd()`, object state management (`OPEN/CLOSE/REOPENING/DROPPING`), `cachefiles_ondemand_init_object()`, `cachefiles_ondemand_clean_object()`, `cachefiles_ondemand_read()`.
- **Dependencies:** `CONFIG_CACHEFILES_ONDEMAND`, anon inode support, xarray request queues and marks, daemon poll/read/write path, object refcounts and unbind pinning.
- **Integration role:** Extends the normal cachefiles pipeline with a userspace protocol: enqueue OPEN/READ/CLOSE messages, hand the daemon anonymous fds, allow daemon writes into cache objects, and signal read completion via ioctl.
- **Risks:** Highest concurrency complexity in the cachefiles subset. There are explicit races between daemon death, xarray flush, `copen`, anon-fd release, and request completion; the code uses barriers, state flags, workqueues, and xarray marks to avoid orphaned or stale requests.
- **Study notes:** Read the protocol in order: OPEN request creation, daemon `read`, `copen` reply, anon-fd lifecycle, READ request generation/completion, CLOSE cleanup, then crash recovery via `restore`.
