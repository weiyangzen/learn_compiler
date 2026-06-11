# Research: sources/bpf-next/security/ipe/fs.h

Source group: `group-004196-c1da99934043`
Grouped report: `Docs/researches/groups/group-004196-c1da99934043_research.md`

## `sources/bpf-next/security/ipe/fs.h`
- Purpose: declarations for policy-specific securityfs node management.
- Important symbols: exported `policy_root`, `ipe_new_policyfs_node()`, `ipe_del_policyfs_node()`.
- Dependencies/config: depends on `policy.h`.
- Integration role: boundary between top-level fs init and per-policy directory implementation.
- Risks/study notes: `policy_root` is marked `__ro_after_init`, so per-policy operations can create/remove children but not replace the root pointer.
