# Research: sources/bpf-next/include/crypto/pcrypt.h

Source group: `group-003714-08a9d86dd4b7`
Grouped report: `Docs/researches/groups/group-003714-08a9d86dd4b7_research.md`

## `sources/bpf-next/include/crypto/pcrypt.h`
Parallel crypto request wrapper around `padata`. `pcrypt_request` embeds `padata_priv` plus caller context, and helpers convert between `pcrypt_request` and `padata_priv`. Integration role is scheduling crypto work in parallel while preserving request-local context; study lifetime rules around embedded async state.
