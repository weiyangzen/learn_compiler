# Research: sources/bpf-next/include/linux/security.h

Source group: `group-003810-a567e623297f`
Grouped report: `Docs/researches/groups/group-003810-a567e623297f_research.md`

## `sources/bpf-next/include/linux/security.h`
- Purpose: central Linux Security Module API header. It declares virtually all security hook entrypoints, exported capability fallbacks, LSM metadata types, lockdown reasons, and extensive config-dependent stub implementations.
- Important symbols/configuration: key abstractions are `struct lsm_prop`, `struct lsm_context`, `enum lockdown_reason`, `enum kernel_load_data_id`, and hundreds of `security_*` hooks spanning exec, fs, inode, file, task, IPC, networking, keys, BPF, perf, io_uring, XFRM, securityfs, and notifications. `CONFIG_SECURITY`, `CONFIG_SECURITY_NETWORK`, `CONFIG_SECURITY_PATH`, `CONFIG_KEYS`, `CONFIG_AUDIT`, `CONFIG_BPF_SYSCALL`, and others decide whether calls dispatch to real LSM code or capability/no-op fallbacks.
- Dependencies/integration/risk/study notes: this header is a cross-subsystem choke point; many subsystems depend on it, and fallback behavior often preserves baseline capability checks via `cap_*` helpers instead of pure no-op. Risks are enormous API surface area, subtle stub semantics, and security-policy differences hidden behind config guards. Study in layers: first lockdown/LSM metadata, then capability fallbacks, then the hook families relevant to your subsystem.
