# Research: sources/bpf-next/security/apparmor/procattr.c

Source group: `group-004194-e3b77e7bca17`
Grouped report: `Docs/researches/groups/group-004194-e3b77e7bca17_research.md`

## `sources/bpf-next/security/apparmor/procattr.c`
Purpose: implements AppArmor’s `/proc/<pid>/attr/*`-related helpers for reading labels and parsing `change_hat` writes.

Important symbols/configuration:
- `aa_getprocattr()` renders a label into a userspace string with optional newline, enforcing namespace visibility.
- `split_token_from_name()` parses `<hex-token>^<hat-name>` input.
- `aa_setprocattr_changehat()` tokenizes one or more NUL-separated hat names and calls `aa_change_hat()`.

Dependencies:
- Uses namespace visibility and label formatting from `policy_ns`/label code, plus domain transition support.
- Depends on `setprocattr` supplying NUL-terminated input.

Integration role:
- Bridges procfs write/read ABI to AppArmor label rendering and hat transitions.

Risks:
- Hat parsing has a hardcoded limit of 16 names.
- Empty or malformed token/name inputs are rejected early; correctness depends on userspace respecting the expected tokenized format.

Study notes:
- The read path is mostly visibility + formatting; the write path is mostly ABI parsing for `change_hat`.
