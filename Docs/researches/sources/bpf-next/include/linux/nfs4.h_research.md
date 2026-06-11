# Research: sources/bpf-next/include/linux/nfs4.h

Source group: `group-003792-5472d9d177cb`
Grouped report: `Docs/researches/groups/group-003792-5472d9d177cb_research.md`

## `sources/bpf-next/include/linux/nfs4.h`
- Purpose: large kernel-side NFSv4/v4.1/v4.2 protocol constant/type catalog.
- Key symbols: ACL structs, `nfs4_stateid`, op enums, status enums, attribute-number enums/bit helpers, session/layout/pNFS enums, callback op enums, helper `seqid_mutating_err()`.
- Dependencies/integration: underpins NFS client/server XDR, state management, ACLs, labels, pNFS, xattrs, and callback handling.
- Risks/study notes: this header is dense and version-layered; attribute bit helpers encode 32-bit word packing rules; correctness of numeric op/status constants is protocol-critical.
