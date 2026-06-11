# Research: sources/bpf-next/security/selinux/include/objsec.h

Source group: `group-004200-b9ec141445a4`
Grouped report: `Docs/researches/groups/group-004200-b9ec141445a4_research.md`

## `sources/bpf-next/security/selinux/include/objsec.h`
- Purpose: defines all SELinux per-object security blobs plus inline accessors to reach them through LSM blob storage.
- Important symbols: `cred_security_struct`, `task_security_struct`, `inode_security_struct`, `file_security_struct`, `superblock_security_struct`, `sk_security_struct`, `bpf_security_struct`, `perf_event_security_struct`, `pkey_security_struct`, and accessors like `selinux_cred()`, `selinux_inode()`, `selinux_sock()`, `current_sid()`.
- Dependencies: kernel object types, `flask.h`, `avc.h`, BPF and networking types, and `selinux_blob_sizes`.
- Integration role: foundational ABI between hook code and the LSM blob allocator; all label state lives in these structs.
- Risks: blob offsets come from `selinux_blob_sizes`, so size/order mismatches are catastrophic; concurrency expectations are per-struct and mixed (some fields are lockless, some spinlock-protected).
- Study notes: start here when decoding any `selinux_*()` accessor call in `hooks.c`; the small task-side AVC directory cache is also defined here.
