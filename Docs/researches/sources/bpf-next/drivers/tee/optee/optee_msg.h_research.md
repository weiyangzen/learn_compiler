# Research: sources/bpf-next/drivers/tee/optee/optee_msg.h

Source group: `group-003361-3d2d3f733ffd`
Grouped report: `Docs/researches/groups/group-003361-3d2d3f733ffd_research.md`

## `sources/bpf-next/drivers/tee/optee/optee_msg.h`
- Purpose/integration: Core OP-TEE message ABI used by both SMC and FF-A transports; defines parameter encodings, `optee_msg_arg`, command IDs, and protected-memory request formats.
- Key symbols/risks/study notes: `struct optee_msg_param_{tmem,rmem,fmem,value}` and `OPTEE_MSG_GET_ARG_SIZE()` underpin all marshaling code; `OPTEE_MSG_ATTR_*` controls conduit-specific interpretation; command set includes session, SHM, async-notif, and protmem operations. Important study point is the distinction between temporary, registered, and FF-A memory references plus the noncontiguous page-list encoding.
