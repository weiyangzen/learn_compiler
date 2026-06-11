# Research: sources/bpf-next/fs/smb/server/proc.c

Source group: `group-003669-e8e093a8a44a`
Grouped report: `Docs/researches/groups/group-003669-e8e093a8a44a_research.md`

## `sources/bpf-next/fs/smb/server/proc.c`
- Purpose: procfs exposure for ksmbd runtime stats and per-CPU counters, plus proc tree initialization/cleanup.
- Important symbols: global `ksmbd_counters`, `ksmbd_proc_create()`, `proc_show_ksmbd_stats()`, `ksmbd_proc_init()`, `ksmbd_proc_reset()`, and `ksmbd_proc_cleanup()`. The request-name table maps SMB2 command codes to proc output labels.
- Dependencies: procfs/seq_file APIs, `server_conf`, stats helpers (`ksmbd_counter_sum`, `percpu_counter_*`), and SMB2 command constants.
- Integration role: observability plumbing. `server.c` initializes procfs early and creates a `sessions` directory, while this file owns top-level `/proc/fs/ksmbd/server` style reporting.
- Risks: counter init is partially incremental, so failure paths must destroy already-initialized counters; `ksmbd_proc_cleanup()` handles that. Proc output format is effectively user-visible API once shipped.
- Study notes: useful for understanding which server metrics are considered stable and important enough to expose.
