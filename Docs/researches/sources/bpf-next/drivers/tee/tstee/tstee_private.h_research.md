# Research: sources/bpf-next/drivers/tee/tstee/tstee_private.h

Source group: `group-003362-ab2795c5af7f`
Grouped report: `Docs/researches/groups/group-003362-ab2795c5af7f_research.md`

## `sources/bpf-next/drivers/tee/tstee/tstee_private.h`
- Purpose: private ABI/constants header for the Trusted Services RPC protocol carried over FF-A.
- Important symbols: `TS_RPC_UUID`, `TS_RPC_PROTOCOL_VERSION`, control-register packing macros, management opcodes (`GET_VERSION`, `RETRIEVE_MEM`, `RELINQ_MEM`, `SERVICE_INFO`), service call field indexes, `struct tstee`, `struct ts_session`, `struct ts_context_data`.
- Dependencies/integration: consumed entirely by `tstee/core.c`; the header maps the 5 FF-A direct-message argument slots to TS RPC protocol fields and embeds a docs URL for the ABI.
- Risks/study notes: these indexes and bitfield macros are effectively wire-format definitions; protocol version is hardcoded to `1`, so future TS RPC revisions will require explicit negotiation updates.
