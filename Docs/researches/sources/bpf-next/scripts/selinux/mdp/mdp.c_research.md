# Research: sources/bpf-next/scripts/selinux/mdp/mdp.c

Source group: `group-004191-6596a60a354d`
Grouped report: `Docs/researches/groups/group-004191-6596a60a354d_research.md`

## `sources/bpf-next/scripts/selinux/mdp/mdp.c`
- Purpose: generates a “dummy” SELinux policy and matching file contexts for a given kernel configuration, granting one base type broad self-access.
- Important symbols: `struct security_class_mapping`; included metadata headers `classmap.h`, `initial_sid_to_string.h`, `policycap_names.h`; macros `FS_USE` and `GENFSCON`; optional MLS mode via `-m`.
- Dependencies/integration: compiled as a host tool against kernel config headers (`linux/kconfig.h`) so emitted policy reflects enabled filesystem/security features. Used directly by `install_policy.sh`.
- Risks/study notes: output policy is intentionally permissive/minimal and not suitable as a real security policy. There is a visible typo risk in `FS_USE("xattr", "ocsfs2")`, and policy generation is compile-time-config dependent, so stale headers would skew output.
