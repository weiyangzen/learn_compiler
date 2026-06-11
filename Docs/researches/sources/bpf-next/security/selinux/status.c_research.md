# Research: sources/bpf-next/security/selinux/status.c

Source group: `group-004202-20c0a02947de`
Grouped report: `Docs/researches/groups/group-004202-20c0a02947de_research.md`

## `sources/bpf-next/security/selinux/status.c`
Purpose: maintains the mmap-exposed SELinux status page used by userspace to observe enforcement and policy reload changes without syscalls.

Important symbols/configuration: `selinux_kernel_status_page()` lazily allocates and initializes the page; `selinux_status_update_setenforce()` and `selinux_status_update_policyload()` update fields under sequence-lock style semantics using `sequence` and `smp_wmb()` barriers.

Dependencies: SELinux global state, `enforcing_enabled()`, and `security_get_allow_unknown()`.

Integration role: userspace-facing notification path for AVC/policy state changes, coordinated with policy reload and setenforce operations in the wider SELinux subsystem.

Risks: sequence updates must remain paired and ordered, or userspace readers can observe torn state. The page is optional and lazily allocated, so callers must handle absence until first access.

Study notes: this is a small file, but it shows the kernel/userspace ABI shape for `/selinux/status`: version, sequence, enforcing, policyload, deny_unknown.
