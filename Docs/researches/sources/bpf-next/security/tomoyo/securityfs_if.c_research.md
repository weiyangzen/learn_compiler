# Research: sources/bpf-next/security/tomoyo/securityfs_if.c

Source group: `group-004205-6618e3b7a08a`
Grouped report: `Docs/researches/groups/group-004205-6618e3b7a08a_research.md`

## `sources/bpf-next/security/tomoyo/securityfs_if.c`
Defines TOMOYO’s `securityfs` control plane under `/sys/kernel/security/tomoyo/`, including the writable `self_domain` interface. Core items are `tomoyo_write_self`/`tomoyo_read_self`, generic control-file wrappers (`tomoyo_open`, `tomoyo_read`, `tomoyo_write`, etc.), and `tomoyo_interface_init` creating named control files keyed by small integer IDs. It depends on TOMOYO control-buffer helpers and `securityfs`; integration-wise this is the userspace administration surface. Risks/study notes: `self_domain` performs live domain reassignment with refcount updates, permission is checked via a manual task ACL path, and interface creation is gated on `tomoyo_enabled` plus current domain being `tomoyo_kernel_domain`.
