# Research: sources/bpf-next/tools/include/uapi/linux/seccomp.h

Source group: `group-004423-a2a3f4606e29`
Grouped report: `Docs/researches/groups/group-004423-a2a3f4606e29_research.md`

## `sources/bpf-next/tools/include/uapi/linux/seccomp.h`
- Purpose: seccomp syscall/prctl UAPI, filter return encodings, userspace notification structs, and notification ioctls.
- Important symbols: `SECCOMP_MODE_*`, `SECCOMP_SET_MODE_*`, filter flags, ordered action values `SECCOMP_RET_*`, `struct seccomp_data`, `seccomp_notif{,_resp,_addfd,_sizes}`, `SECCOMP_IOCTL_NOTIF_*`.
- Dependencies: `<linux/compiler.h>`, `<linux/types.h>` and ioctl macros via included headers in consumers.
- Integration role: consumed by sandboxes, container runtimes, syscall supervisors, and tooling that brokers `SECCOMP_RET_USER_NOTIF`.
- Risks: action ordering is semantic, not cosmetic; notification continue path has explicit TOCTOU caveats and is not a security-policy primitive; struct sizes matter for `GET_NOTIF_SIZES`.
- Study notes: lower 16 bits of return values carry auxiliary data; the file documents precedence rules when stacking user notification and ptrace-like tracing filters.
