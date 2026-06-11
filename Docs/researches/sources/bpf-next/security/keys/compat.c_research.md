# Research: sources/bpf-next/security/keys/compat.c

Source group: `group-004196-c1da99934043`
Grouped report: `Docs/researches/groups/group-004196-c1da99934043_research.md`

## `sources/bpf-next/security/keys/compat.c`
- Purpose: 32-bit compatibility syscall dispatcher for `keyctl()` on 64-bit kernels.
- Important symbols: `COMPAT_SYSCALL_DEFINE5(keyctl, ...)` switch over `KEYCTL_*` commands, mapping compat pointers through `compat_ptr()` where needed.
- Dependencies/config: general keyctl internal entry points from `internal.h`, plus `CONFIG_COMPAT`.
- Integration role: syscall ABI shim preserving keyctl functionality for compat tasks.
- Risks/study notes: command-specific argument interpretation is manual and brittle; unsupported commands default to `-EOPNOTSUPP`.
