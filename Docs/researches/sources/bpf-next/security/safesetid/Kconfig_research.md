# Research: sources/bpf-next/security/safesetid/Kconfig

Source group: `group-004199-b46b64aa2374`
Grouped report: `Docs/researches/groups/group-004199-b46b64aa2374_research.md`

## `sources/bpf-next/security/safesetid/Kconfig`
- Purpose: Kconfig entry for the SafeSetID LSM.
- Important configuration: `CONFIG_SECURITY_SAFESETID`, depends on `SECURITY`, selects `SECURITYFS`, default `n`.
- Dependencies/integration: enables an LSM that constrains `set*uid`, `set*gid`, and related capability uses using a system-wide whitelist.
- Risks/study notes: help text makes clear this is not just syscall filtering; it also blocks auxiliary uses of `CAP_SETUID`/`CAP_SETGID` such as user namespace ID mapping setup.
