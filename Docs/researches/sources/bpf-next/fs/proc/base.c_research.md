# Research: sources/bpf-next/fs/proc/base.c

Source group: `group-003652-a4983298a27f`
Grouped report: `Docs/researches/groups/group-003652-a4983298a27f_research.md`

## `sources/bpf-next/fs/proc/base.c`
- Purpose: main per-process procfs implementation, covering `/proc/<pid>` and `/proc/<pid>/task/<tid>` inode instantiation, lookup/readdir, permissions, and many concrete file operations (`cmdline`, `mem`, `maps` links, OOM knobs, timerslack, attributes, etc.).
- Important symbols: `struct pid_entry` and its macros (`DIR`, `REG`, `ONE`, `LNK`, `ATTR`), `proc_pid_lookup()`, `proc_pid_readdir()`, `proc_task_lookup()`, `proc_task_readdir()`, `proc_pid_make_inode()`, `proc_fill_cache()`, `proc_mem_open()/mem_rw()`, and the large `tgid_base_stuff[]` / `tid_base_stuff[]` entry tables.
- Configuration: many entries are behind `CONFIG_*` blocks (`SECURITY`, `STACKTRACE`, `SCHED_INFO`, `TIME_NS`, `ELF_CORE`, `USER_NS`, `KSM`, etc.). Early boot param `proc_mem.force_override=` sets `proc_mem_force_override`.
- Dependencies: deep coupling to task lifetime, pid namespaces, ptrace permission checks, task/mm internals, seqfiles, LSM hooks, user namespaces, mount namespace views, and procfs-specific helpers from `internal.h`, `fd.h`, and other proc files.
- Integration role: this is the procfs process tree hub. It wires formatter functions from `array.c`, fd helpers from `fd.c`, namespace/mount/map operations from other proc modules, and exposes the per-task filesystem ABI.
- Risks: very high. Task lifetime, permission checks, and proc ABI stability all intersect here. Notable sensitive areas are `/proc/<pid>/mem`, symlink targets (`cwd`, `root`, `exe`, `map_files`), hidepid behavior, and mutable control files such as OOM knobs or `loginuid`.
- Study notes: start with `struct pid_entry` tables to see the exported filesystem surface, then trace instantiation (`proc_pident_instantiate`, `proc_pid_instantiate`, `proc_task_instantiate`). `proc_mem_*` is the most security-sensitive path in this subset.
