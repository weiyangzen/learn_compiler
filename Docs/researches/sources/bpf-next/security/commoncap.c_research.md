# Research: sources/bpf-next/security/commoncap.c

Source group: `group-004194-e3b77e7bca17`
Grouped report: `Docs/researches/groups/group-004194-e3b77e7bca17_research.md`

## `sources/bpf-next/security/commoncap.c`
Purpose: the default “capability” LSM implementation, covering capability checks, exec-time file capabilities, xattr capability conversion, setuid fixups, prctl capability controls, and related permission hooks.

Important symbols/configuration:
- Core checks: `cap_capable_helper`, `cap_capable`, `cap_ptrace_access_check`, `cap_ptrace_traceme`, `cap_capset`.
- File capability/xattr handling: `cap_inode_getsecurity`, `cap_convert_nscap`, `get_vfs_caps_from_disk`, `get_file_caps`.
- Exec credential derivation: `cap_bprm_creds_from_file`, `handle_privileged_root`, `bprm_caps_from_vfs_caps`.
- UID transition handling: `cap_task_fix_setuid`, `cap_emulate_setxuid`.
- Other hooks: xattr set/remove, scheduler/nice/ioprio, `task_prctl`, low mmap, VM memory, killpriv.
- LSM registration is under `CONFIG_SECURITY`; KUnit inclusion is gated by `CONFIG_SECURITY_COMMONCAP_KUNIT_TEST`.

Dependencies:
- Heavy use of creds, user namespaces, vfs xattrs, idmapped mounts, tracepoints, securebits, key/capability helpers, and the LSM hook framework.

Integration role:
- This is the baseline capability security module that other LSMs layer alongside. It also performs important ABI translation for `security.capability` xattrs across user namespaces and mount idmaps.

Risks:
- Extremely policy-critical and stateful: exec-time capability composition, securebits, ambient caps, and idmapped xattr conversion are all subtle.
- Namespace-root logic (`kuid_root_in_ns`, `vfsuid_root_in_currentns`) directly affects capability exposure across mounts and namespaces.
- Capability/xattr conversion paths allocate transformed buffers and depend on callers to handle ownership correctly.

Study notes:
- The file splits naturally into: capability checks, filesystem capability xattr translation, exec credential construction, setuid fixups, and LSM registration.
- Watch the distinction between v2/v3 capability xattrs and between current namespace vs filesystem namespace root mappings.
