# Research: sources/bpf-next/security/device_cgroup.c

Source group: `group-004194-e3b77e7bca17`
Grouped report: `Docs/researches/groups/group-004194-e3b77e7bca17_research.md`

## `sources/bpf-next/security/device_cgroup.c`
Purpose: implements legacy device cgroup access control plus optional BPF cgroup device hook composition.

Important symbols/configuration:
- State: `struct dev_cgroup`, `struct dev_exception_item`, `enum devcg_behavior`.
- Rule management: `dev_exception_add/rm/clean`, `dev_exceptions_copy/move`.
- Matching/validation: `match_exception`, `match_exception_partial`, `verify_new_ex`, `parent_has_perm`, `parent_allows_removal`, `revalidate_active_exceptions`, `propagate_exception`.
- User-facing control file path: `devcgroup_update_access`, `devcgroup_access_write`, `devcgroup_seq_show`, `dev_cgroup_files[]`.
- Runtime check: `devcgroup_check_permission()` first runs `BPF_CGROUP_RUN_PROG_DEVICE_CGROUP`, then legacy logic if enabled.

Dependencies:
- Uses cgroup core CSS lifecycle, RCU, mutexes, seq_file, and optionally BPF cgroup device programs.

Integration role:
- Enforces hierarchical device access policy in cgroup v1-style interface, while composing with BPF-based policy when configured.

Risks:
- Hierarchy semantics are subtle: default allow/deny flips the meaning of exception lists.
- Concurrency depends on correct pairing of `devcgroup_mutex` and RCU list traversal.
- Parsing of `allow`/`deny` strings is manual and security-sensitive.

Study notes:
- The three key hierarchy behaviors are parent validation, revalidation after parent changes, and propagation of new restrictions.
- Legacy and BPF checks are combined, not mutually exclusive.
