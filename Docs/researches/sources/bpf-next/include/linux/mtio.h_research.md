# Research: sources/bpf-next/include/linux/mtio.h

Source group: `group-003790-cd1ccd17387c`
Grouped report: `Docs/researches/groups/group-003790-cd1ccd17387c_research.md`

## `sources/bpf-next/include/linux/mtio.h`
- Purpose: compat-ioctl helpers for tape drivers, defining 32-bit userspace layouts and copyout wrappers.
- Important symbols: `struct mtget32`, `struct mtpos32`, `MTIOCGET32`, `MTIOCPOS32`, `put_user_mtget()`, `put_user_mtpos()`.
- Dependencies/integration: bridges native kernel `struct mtget/mtpos` from `uapi/linux/mtio.h` to compat syscalls via `in_compat_syscall()`, `copy_to_user()`, and `put_user()`.
- Risks/study notes: only covers copy-to-user direction; callers still own ioctl dispatch and source struct population. The wrappers normalize failures to `-EFAULT`.
