# Research: sources/bpf-next/fs/ocfs2/dlm/dlmapi.h

Source group: `group-003640-fa5feafd395d`
Grouped report: `Docs/researches/groups/group-003640-fa5feafd395d_research.md`

## `sources/bpf-next/fs/ocfs2/dlm/dlmapi.h`
Externally exported DLM API and status/flag definitions used by OCFS2 and possibly other in-kernel consumers. Important items are `enum dlm_status`, `struct dlm_lockstatus`, mode constants (`LKM_*`), AST/BAST callback typedefs, and the entry points `dlmlock()`, `dlmunlock()`, domain register/unregister, and eviction callback registration. It translates DLM semantics into a stable caller-facing contract and explicitly documents which flags are unsupported by this implementation. Risks are semantic, not algorithmic: status codes must stay aligned with debugging output, callers are only allowed to touch parts of `dlm_lockstatus`, and many flags exist but are unsupported or internal-only.
