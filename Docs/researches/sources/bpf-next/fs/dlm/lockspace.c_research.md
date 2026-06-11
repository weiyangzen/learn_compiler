# Research: sources/bpf-next/fs/dlm/lockspace.c

Source group: `group-003560-5ce17c3cb1c8`
Grouped report: `Docs/researches/groups/group-003560-5ce17c3cb1c8_research.md`

## `sources/bpf-next/fs/dlm/lockspace.c`
- Purpose: creates, registers, starts, stops, and releases lockspaces; owns global lockspace lists, sysfs/kobject integration, and thread/lifetime orchestration.
- Important symbols: `new_lockspace()` allocates and initializes `struct dlm_ls`; `release_lockspace()` performs orderly shutdown; `dlm_find_lockspace_{global,local,device}()` and `dlm_put_lockspace()` manage lookup refs; `do_uevent()` coordinates with userspace control (`dlm_controld`) through sysfs and uevents.
- Configuration/surfaces: sysfs attrs include `control`, `event_done`, `id`, `nodir`, `recover_status`, `recover_nodeid`; `dlm_kset` names the sysfs namespace; `DLM_LSFL_FS` and `DLM_LSFL_SOFTIRQ` alter lockspace behavior during creation.
- Dependencies: ties together midcomms, callback worker setup, recoverd thread, user daemon availability, requestqueue cleanup, member management, and debugfs creation/removal.
- Integration role: this is the subsystem root object manager. `lock.c` assumes `dlm_ls` fields and worker/timer primitives are already initialized here, while recovery/userland coordination starts here via uevents and sysfs writes.
- Risks: lifetime ordering is subtle. Startup waits for recoverd to acquire `ls_in_recovery`; shutdown must stop recoverd, block timers, deregister device/debugfs, purge pending queues, and only then defer final free via `ls_free_work`. The code uses both `ls_create_count` and `ls_count`, so ref/ownership bugs would be costly.
- Study notes: `new_lockspace()` is the best map of `struct dlm_ls` initialization. The release path also shows which subsystems are considered externally visible versus purely internal.
