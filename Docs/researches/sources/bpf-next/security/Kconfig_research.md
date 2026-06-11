# Research: sources/bpf-next/security/Kconfig

Source group: `group-004191-6596a60a354d`
Grouped report: `Docs/researches/groups/group-004191-6596a60a354d_research.md`

## `sources/bpf-next/security/Kconfig`
- Purpose: top-level kernel security configuration menu defining core security toggles, LSM ordering, and inclusion of submodule Kconfigs.
- Important symbols/configuration: `SECURITY`, `SECURITYFS`, `SECURITY_NETWORK*`, `LSM_MMAP_MIN_ADDR`, `STATIC_USERMODEHELPER*`, `LSM`, and the legacy-major-LSM `choice`; also wires in many subtrees with `source`.
- Dependencies/integration: depends on broad kernel config symbols (`SYSFS`, `MULTIUSER`, `AUDIT`, `KUNIT`, architecture capability symbols). It is the integration hub for SELinux, AppArmor, Smack, TOMOYO, Landlock, IPE, integrity, and hardening configs.
- Risks/study notes: defaults encode policy decisions, especially the ordered `LSM` string and legacy conversion choice. Some options explicitly exclude known incompatible subsystems (`MSEAL_SYSTEM_MAPPINGS` vs `CHECKPOINT_RESTORE`).
