# Research: sources/bpf-next/fs/dlm/user.c

Source group: `group-003561-5d36c1d0d020`
Grouped report: `Docs/researches/groups/group-003561-5d36c1d0d020_research.md`

## `sources/bpf-next/fs/dlm/user.c`
- Purpose: userspace ABI for DLM lockspaces and lock operations via misc devices, plus AST/BAST delivery back to processes.
- Important symbols: compat structs (`dlm_write_request32`, `dlm_lock_result32`), `dlm_user_add_ast()`, device ops `device_open/read/write/close/poll`, control/monitor devices, lockspace create/remove helpers.
- Dependencies: miscdevice, userspace ABI headers (`linux/dlm_device.h`), lockspace/lock/user helpers, `lvb_table.h`, callback allocation from `memory.c`.
- Integration role: translates device writes into lock/unlock/deadlock/purge/create/remove operations; translates queued callbacks into `struct dlm_lock_result` records returned on read.
- Risks: ABI handling is delicate across compat/native layouts and pointer fields; closing races are guarded by proc flags and `ls_clear_proc_locks`; monitor-device semantics affect cluster shutdown behavior when `dlm_controld` disappears.
- Study notes: end-of-life lock detection (`lkb_is_endoflife()`) is important because the kernel keeps the LKB alive until the final AST is read even when the user-visible lock is no longer usable.
