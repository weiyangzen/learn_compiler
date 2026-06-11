# Research: sources/bpf-next/include/net/scm.h

Source group: `group-003839-8d41b4e9994c`
Grouped report: `Docs/researches/groups/group-003839-8d41b4e9994c_research.md`

## `sources/bpf-next/include/net/scm.h`
- Purpose: ancillary data / SCM credential and file-descriptor passing support for sockets.
- Important symbols: `SCM_MAX_FD`, `struct scm_creds`, `struct scm_fp_list`, `struct scm_cookie`, and helpers `scm_set_cred()`, `scm_destroy()`, `scm_send()`, `scm_recv_one_fd()`.
- Dependencies/integration: integrates VFS file references, task credentials, pid refs, optional UNIX-socket graph tracking under `CONFIG_UNIX`, and LSM security labels under `CONFIG_SECURITY_NETWORK`.
- Risks: lifetime/refcount handling is central: `pid` refs, passed file refs, optional inflight UNIX bookkeeping. `scm_send()` zeroes and seeds credentials conditionally; callers must pair receive/destroy paths correctly.
- Study notes: `scm_cookie` is the transient parse/result object, while `scm_fp_list` is the refcounted descriptor bundle. The config guards show which parts are generic vs UNIX/LSM-specific.
