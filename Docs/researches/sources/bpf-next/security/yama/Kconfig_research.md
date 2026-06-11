# Research: sources/bpf-next/security/yama/Kconfig

Source group: `group-004205-6618e3b7a08a`
Grouped report: `Docs/researches/groups/group-004205-6618e3b7a08a_research.md`

## `sources/bpf-next/security/yama/Kconfig`
Adds `CONFIG_SECURITY_YAMA`, a bool LSM option gated by `SECURITY` and defaulting to `n`. It documents Yama as a stackable DAC-hardening module focused on ptrace restrictions and points to `Documentation/admin-guide/LSM/Yama.rst`. Integration role is purely build/config selection; study note: it is intentionally optional and stackable with other LSMs.
