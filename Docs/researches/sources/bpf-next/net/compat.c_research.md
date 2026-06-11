# Research: sources/bpf-next/net/compat.c

Source group: `group-004045-e3b09b21bd0e`
Grouped report: `Docs/researches/groups/group-004045-e3b09b21bd0e_research.md`

## `sources/bpf-next/net/compat.c`
Purpose: 32-bit compatibility layer for networking syscalls and ancillary data on compat tasks.

Important symbols/configuration: `__get_compat_msghdr`, `get_compat_msghdr`, `cmsghdr_from_user_compat_to_kern`, `put_cmsg_compat`, `scm_detach_fds_compat`, and `COMPAT_SYSCALL_DEFINE*` wrappers including `socketcall`. `CONFIG_COMPAT_32BIT_TIME` gates a legacy `recvmmsg_time32` entry point.

Dependencies: generic socket/syscall internals, SCM fd passing, compat pointer conversion, audit, and user-copy helpers. Not Ceph-specific despite being in the manifest.

Integration role: ABI adaptation layer that repacks 32-bit userspace socket/message layouts into native kernel forms and back, especially control-message alignment differences.

Risks: user-memory parsing is length/alignment sensitive; ancillary-data conversion mixes compat/native header sizes and time structure translation; `socketcall` multiplexing preserves old ABI surface and broadens bug impact.

Study notes: focus on the control-message conversion path first; it is the most error-prone and the reason this file exists.
