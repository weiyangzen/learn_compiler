# Research: sources/bpf-next/kernel/time/namespace.c

Source group: `group-003938-a1211d7015fb`
Grouped report: `Docs/researches/groups/group-003938-a1211d7015fb_research.md`

## `sources/bpf-next/kernel/time/namespace.c`
- Purpose: implements time namespace lifecycle, install/fork semantics, offset management, proc namespace operations, and host-time conversion helpers.
- Important symbols/config:
  - `do_timens_ktime_to_host()`: subtracts namespace offset for MONOTONIC/BOOTTIME(_ALARM) absolute times, clamping expired/overflow cases.
  - Namespace creation path: `clone_time_ns()`, `copy_time_ns()`, `free_time_ns()`.
  - Install/fork hooks: `timens_install()`, `timens_on_fork()`, `timens_commit()` call site linkage.
  - Proc-facing ops: `proc_timens_show_offsets()`, `proc_timens_set_offset()`, `timens_operations`, `timens_for_children_operations`.
  - Global writer lock: `DEFINE_MUTEX(timens_offset_lock)`.
- Dependencies/integration:
  - Depends on `user_namespace` accounting (`ucounts`), `nsproxy`, proc namespace framework, VDSO support helpers, and namespace tree bookkeeping.
  - Alarmtimer and other time syscalls consume namespace offsets via `timens_ktime_to_host()` and namespace-aware getters.
- Risks/study notes:
  - Offsets are mutable only until frozen; `proc_timens_set_offset()` refuses later writes with `-EACCES`.
  - `timens_install()` requires single-threaded task context plus `CAP_SYS_ADMIN` in both namespace hierarchies.
  - Only MONOTONIC and BOOTTIME offsets are configurable here; REALTIME is not namespaced in this code.
