# Research: sources/bpf-next/security/integrity/iint.c

Source group: `group-004194-e3b77e7bca17`
Grouped report: `Docs/researches/groups/group-004194-e3b77e7bca17_research.md`

## `sources/bpf-next/security/integrity/iint.c`
Purpose: integrity subsystem shared support for securityfs directory creation and deferred key loading.

Important symbols/configuration:
- Global `integrity_dir`.
- `integrity_kernel_read()` wraps `__kernel_read()` without normal security/locking checks.
- `integrity_load_keys()` loads IMA X.509 keys and, if IMA X.509 auto-load is disabled, EVM X.509 keys.
- `integrity_fs_init()` / `integrity_fs_fini()` manage `/sys/kernel/security/integrity`.

Dependencies:
- Uses securityfs and external `ima_load_x509()` / `evm_load_x509()` functions.

Integration role:
- Shared bootstrap layer used by EVM and likely IMA to place common files under `securityfs` and to populate trust material once rootfs is ready.

Risks:
- `integrity_kernel_read()` intentionally bypasses usual checks; callers must be trusted internal paths.
- `integrity_fs_fini()` only removes the directory when empty.

Study notes:
- This file is infrastructure, not policy; it wires together the integrity subtree and late key loading.
