# Research: sources/bpf-next/security/landlock/syscalls.c

Source group: `group-004198-f41009c5677a`
Grouped report: `Docs/researches/groups/group-004198-f41009c5677a_research.md`

## `sources/bpf-next/security/landlock/syscalls.c`
Purpose: implements Landlock userspace ABI: ruleset creation, rule addition, and self-restriction. Important symbols: initialization gate `is_initialized()`, compatibility copier `copy_min_struct_from_user()`, ABI shape verifier `build_check_abi()`, ruleset FD ops, `landlock_abi_version = 9`, syscall bodies `landlock_create_ruleset`, `landlock_add_rule`, `landlock_restrict_self`, and helpers `get_ruleset_from_fd()`, `get_path_from_fd()`, `add_rule_path_beneath()`, `add_rule_net_port()`. Dependencies: VFS, anon-inode, cred/security APIs, UAPI `landlock.h`, and Landlock subsystems `ruleset`, `fs`, `net`, `tsync`, `domain`. Integration role: sole kernel ABI boundary for creating policy objects and attaching them to credentials. Risks/study notes: many error paths are deliberately future-proofed via size/flag checks; `restrict_self` has special `ruleset_fd == -1` semantics for log-subdomain control, and TSYNC can restart or fail independently of normal merge logic.
