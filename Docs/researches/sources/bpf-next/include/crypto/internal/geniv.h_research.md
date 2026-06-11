# Research: sources/bpf-next/include/crypto/internal/geniv.h

Source group: `group-003714-08a9d86dd4b7`
Grouped report: `Docs/researches/groups/group-003714-08a9d86dd4b7_research.md`

## `sources/bpf-next/include/crypto/internal/geniv.h`
Minimal internal AEAD geniv wrapper interface exposing `aead_geniv_ctx` plus alloc/init/exit helpers. It depends on internal AEAD instance machinery and carries child transform plus aligned salt. Study this as template glue for generated-IV AEAD modes; risks are mostly correct child ownership and salt sizing/alignment.
