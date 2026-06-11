# Research: sources/bpf-next/include/linux/seccomp.h

Source group: `group-003810-a567e623297f`
Grouped report: `Docs/researches/groups/group-003810-a567e623297f_research.md`

## `sources/bpf-next/include/linux/seccomp.h`
- Purpose: top-level seccomp interface for syscall filtering/runtime enforcement, exposing mode queries, `prctl` hooks, filter lifecycle helpers, and configuration-dependent stubs.
- Important symbols/configuration: `SECCOMP_FILTER_FLAG_MASK` centralizes accepted filter flags; `secure_computing()` checks per-thread syscall work and dispatches to `__secure_computing()` when `CONFIG_HAVE_ARCH_SECCOMP_FILTER` is set. `CONFIG_SECCOMP`, `CONFIG_SECCOMP_FILTER`, and `CONFIG_CHECKPOINT_RESTORE` gate real implementations vs `-EINVAL`/no-op fallbacks.
- Dependencies/integration/risk/study notes: depends on UAPI seccomp constants, `struct seccomp` from `seccomp_types.h`, thread-info syscall work flags, and arch-specific seccomp hooks. Risks are config-driven semantic differences and subtle ABI/version handling for notification structs (`SECCOMP_NOTIFY_ADDFD_SIZE_*`). Study the config matrix first; most callers only need `secure_computing()`, `prctl_*`, and filter ref/lifetime helpers.
