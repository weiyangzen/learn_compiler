# Research: sources/bpf-next/kernel/capability.c

Source group: `group-003907-67ccad8590c1`
Grouped report: `Docs/researches/groups/group-003907-67ccad8590c1_research.md`

## `sources/bpf-next/kernel/capability.c`
Purpose: core capability syscall and helper implementation for the kernel. It handles userspace `capget`/`capset`, capability checks against user namespaces, and inode/file-related privilege helpers.

Important symbols/configuration:
- `int file_caps_enabled = 1` plus `__setup("no_file_caps", ...)` provides a boot-time kill switch for file capabilities.
- `cap_validate_magic()` validates userspace capability ABI versions and chooses how many `u32` words to copy; it explicitly warns for v1/v2 legacy users.
- `SYSCALL_DEFINE2(capget, ...)` and `SYSCALL_DEFINE2(capset, ...)` are the userspace ABI entry points.
- `mk_kernel_cap()` reconstructs a 64-bit `kernel_cap_t` from legacy split fields and masks with `CAP_VALID_MASK`.
- `ns_capable_common()` centralizes current-task capability checks, including invalid-cap `BUG()` handling and `PF_SUPERPRIV` marking on success.
- `file_ns_capable()`, `capable_wrt_inode_uidgid()`, and `ptracer_capable()` are narrower helpers for file-open creds, inode UID/GID mapping, and ptrace checks.

Dependencies:
- Strongly coupled to LSM hooks via `security_capget()`, `security_capset()`, and `security_capable()`.
- Uses task/cred/RCU infrastructure, user namespace APIs, audit logging, and userspace copy helpers.

Integration role:
- This is the bridge between capability ABI semantics and current kernel security policy.
- Namespace-aware helpers are likely called throughout filesystem, procfs, ptrace, and mount/userns code.

Risks:
- ABI compatibility behavior intentionally truncates upper capability bits for old userspace during `capget`; this is fail-safe but can surprise legacy tools.
- `ns_capable_common()` treats invalid capability IDs as kernel-fatal via `BUG()`.
- Permission results depend on security module behavior, so callers must not assume pure capability-bit logic.

Study notes:
- The main distinction is between checking another task (`has_ns_capability*`) vs current task (`ns_capable*` / `capable()`).
- `capset` only permits modifying current task creds now; non-self pid targets are rejected with `-EPERM`.
