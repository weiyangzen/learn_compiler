# Research: sources/bpf-next/fs/autofs/dev-ioctl.c

Source group: `group-003526-9213667b913e`
Grouped report: `Docs/researches/groups/group-003526-9213667b913e_research.md`

## `sources/bpf-next/fs/autofs/dev-ioctl.c`
Purpose: misc-device control plane for autofs daemons, հատկապես when the mountpoint is obscured by another mount and normal mountpoint ioctls are impractical. Important pieces are user-parameter validation/copying, `lookup_dev_ioctl()` dispatch, path-based mount discovery (`find_autofs_mount()`), and command handlers for open/close mount, ready/fail, set pipefd, catatonic mode, timeout, requester, expire, askumount, and ismountpoint. Integration is with `autofs_sb_info`, daemon pipe/waitqueue logic, miscdevice registration, and namespace-sensitive PID handling; risks are user input validation, fd/path confusion, and privilege checks around `CAP_SYS_ADMIN` and `oz` mode.
