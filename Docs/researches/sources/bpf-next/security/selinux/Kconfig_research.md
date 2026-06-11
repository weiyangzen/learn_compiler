# Research: sources/bpf-next/security/selinux/Kconfig

Source group: `group-004199-b46b64aa2374`
Grouped report: `Docs/researches/groups/group-004199-b46b64aa2374_research.md`

## `sources/bpf-next/security/selinux/Kconfig`
- Purpose: SELinux feature and tuning configuration.
- Important configuration: `CONFIG_SECURITY_SELINUX` depends on `SECURITY_NETWORK && AUDIT && NET && INET` and selects `NETWORK_SECMARK`. Optional knobs include boot disable support, development/permissive behavior, AVC stats, sidtab/AVC hash sizes, SID-to-string cache size, and debug logging.
- Dependencies/integration: hash-size options directly tune structures used in SELinux core code such as the AVC and sidtab. Development mode changes default boot behavior to permissive unless `enforcing=1` is passed.
- Risks/study notes: several options change operational characteristics rather than just build size. `SECURITY_SELINUX_DEBUG` is explicitly for kernel developers and expects `CONFIG_DYNAMIC_DEBUG` for practical control.
