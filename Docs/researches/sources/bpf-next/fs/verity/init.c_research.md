# Research: sources/bpf-next/fs/verity/init.c

Source group: `group-003682-34429301e140`
Grouped report: `Docs/researches/groups/group-003682-34429301e140_research.md`

## `sources/bpf-next/fs/verity/init.c`
Purpose: subsystem initialization and ratelimited logging for fs-verity.

- Important symbols: `fsverity_msg()` is the central logger with inode-aware formatting; `fsverity_init()` runs `fsverity_check_hash_algs()`, info-cache setup, verification workqueue init, sysctl registration, signature init, and BPF init.
- Configuration: under `CONFIG_SYSCTL`, `/proc/sys/fs/verity/require_signatures` is registered when builtin signatures are enabled.
- Dependencies: tracepoint creation via `CREATE_TRACE_POINTS`, ratelimit infrastructure, and init helpers from other fs-verity files.
- Integration role: boot-time wiring for the whole subsystem, using `late_initcall`.
- Risks: if early init of hash table/workqueue/keyring fails, later functionality cannot recover; sysctl exposure changes runtime policy.
- Study notes: `fsverity_msg()` is the standard error path used by most other files, so its format explains later log strings.
