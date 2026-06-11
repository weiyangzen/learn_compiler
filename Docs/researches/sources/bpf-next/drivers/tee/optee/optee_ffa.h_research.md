# Research: sources/bpf-next/drivers/tee/optee/optee_ffa.h

Source group: `group-003361-3d2d3f733ffd`
Grouped report: `Docs/researches/groups/group-003361-3d2d3f733ffd_research.md`

## `sources/bpf-next/drivers/tee/optee/optee_ffa.h`
- Purpose/integration: FF-A-side ABI contract shared with secure world; defines service IDs, versioning, capability bits, yielding-call semantics, async notification limits, and protected-memory commands.
- Key symbols/risks/study notes: `OPTEE_FFA_{GET_API_VERSION,EXCHANGE_CAPABILITIES,YIELDING_CALL_WITH_ARG,...}` and `OPTEE_FFA_SEC_CAP_*` drive most of `ffa_abi.c`; comments define exact register layout and resume protocol. This header is binary-interface critical: any drift from secure-world definitions breaks interop immediately.
