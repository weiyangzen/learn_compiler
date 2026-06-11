# Research: sources/bpf-next/include/uapi/linux/seccomp.h

Source group: `group-003880-9c7aa1a67ce1`
Grouped report: `Docs/researches/groups/group-003880-9c7aa1a67ce1_research.md`

## `sources/bpf-next/include/uapi/linux/seccomp.h`
- Purpose: seccomp syscall/filter/notifier UAPI.
- Important symbols/config: seccomp modes `SECCOMP_MODE_*`, operations `SECCOMP_SET_MODE_*`, filter flags, return-action encodings `SECCOMP_RET_*`, `struct seccomp_data`, notification structs (`seccomp_notif`, `seccomp_notif_resp`, `seccomp_notif_addfd`), and notification ioctls.
- Dependencies/integration: used by `prctl(PR_SET_SECCOMP)` and `seccomp()` syscall; user notification path uses dedicated fd ioctls.
- Risks: action values are ordered by signed priority, so custom logic must preserve upper/lower-bit semantics. `SECCOMP_USER_NOTIF_FLAG_CONTINUE` is explicitly unsafe for security enforcement due to TOCTOU.
- Study notes: the header documents the security model well; the notifier path is supervisory, not a sandbox bypass-proof policy engine.
