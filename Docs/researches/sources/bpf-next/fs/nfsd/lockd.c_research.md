# Research: sources/bpf-next/fs/nfsd/lockd.c

Source group: `group-003617-c93f6f50beb2`
Grouped report: `Docs/researches/groups/group-003617-c93f6f50beb2_research.md`

## `sources/bpf-next/fs/nfsd/lockd.c`
- Purpose: supplies the binding layer that lets lockd/NLM open and close NFSD-backed files without a hard dependency on client code.
- Important symbols: `nlm_fopen()` converts an NLM filehandle to `svc_fh`, applies relaxed NLM-specific access flags, and calls `nfsd_open()`; `nfsd_lockd_init()`/`shutdown()` publish `nfsd_nlm_ops`.
- Dependencies/configuration: depends on `<linux/lockd/bind.h>`, `nfsd_open()`, and `fh_*` helpers. Uses `NFSD_MAY_NLM`, `NFSD_MAY_OWNER_OVERRIDE`, and `NFSD_MAY_BYPASS_GSS`.
- Integration role: adapter from lockd’s generic `nlmsvc_binding` hooks to the nfsd open path.
- Risks/study notes: error translation is policy-heavy. `nfserr_jukebox` becomes `-EWOULDBLOCK` to trigger client retry when delegations conflict, while most other NFS errors collapse to `-ENOLCK`.
