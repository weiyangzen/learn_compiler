# Research: sources/bpf-next/include/linux/nfs3.h

Source group: `group-003792-5472d9d177cb`
Grouped report: `Docs/researches/groups/group-003792-5472d9d177cb_research.md`

## `sources/bpf-next/include/linux/nfs3.h`
- Purpose: tiny NFSv3-specific kernel supplement over uapi definitions.
- Key symbols: `NFS3_POST_OP_ATTR_WORDS`.
- Dependencies/integration: used by XDR/decoder code sizing post-op attribute payloads.
- Risks/study notes: purely a sizing constant; behavior lives elsewhere.
