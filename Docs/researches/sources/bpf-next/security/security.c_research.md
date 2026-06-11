# Research: sources/bpf-next/security/security.c

Source group: `group-004199-b46b64aa2374`
Grouped report: `Docs/researches/groups/group-004199-b46b64aa2374_research.md`

## `sources/bpf-next/security/security.c`
- Purpose: central LSM dispatch and object-blob management layer. It defines how hooks are registered, invoked, and exported across the kernel.
- Important symbols: global state `lsm_active_cnt`, `lsm_idlist`, `blob_sizes`; static-call infrastructure `LSM_STATIC_CALL`, `call_int_hook`, `call_void_hook`, `lsm_for_each_hook`; blob alloc helpers like `lsm_blob_alloc()`, `lsm_cred_alloc()`, `lsm_inode_alloc()`; syscall-facing helpers `security_getselfattr()` / `security_setselfattr()`.
- Dependencies/integration: this file is the bridge between every subsystem and registered LSMs. Visible wrappers cover creds, tasks, VFS/inodes, files, sockets/networking, keys, audit, BPF, xfrm, perf, io_uring, block devices, and the new self-attribute ABI used by `lsm_syscalls.c`.
- Risks/study notes: many wrappers short-circuit on `IS_PRIVATE(...)`, so private/internal inodes bypass LSM checks by design. The self-attribute ABI is size-sensitive: `security_getselfattr()` accumulates variable-length `struct lsm_ctx` records and can return `-E2BIG` after still updating total size; `security_setselfattr()` validates embedded lengths against the copied user buffer before dispatching by LSM ID. For study, start with the hook macros, then object allocation/free lifecycles, then a few representative wrappers such as `security_inode_*`, `security_file_*`, and `security_socket_*`.
