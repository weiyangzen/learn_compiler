# Research: sources/bpf-next/include/linux/greybus/operation.h

Source group: `group-003760-d2bbe930043e`
Grouped report: `Docs/researches/groups/group-003760-d2bbe930043e_research.md`

## `sources/bpf-next/include/linux/greybus/operation.h`
- Purpose: Greybus RPC/message execution core API.
- Important symbols/config: default timeout, response-bit constant, `enum gb_operation_result`, size bounds, `struct gb_message`, operation flags (`INCOMING`, `UNIDIRECTIONAL`, `SHORT_RESPONSE`, `CORE`), and `struct gb_operation` containing connection/request/response, type/id/result, async work/completion/timer, refcount/waiters, active state, linkage, and private data.
- Dependencies/integration: sits atop `gb_connection`; host controllers handle `gb_message`, while protocol code uses create/send/cancel helpers and synchronous wrappers.
- Risks: lifecycle is non-trivial because operations can be async, incoming, timed out, cancelled, or unidirectional; message buffer ownership and short-response handling are contract-sensitive.
- Study notes: inline helpers document the intended surface area for protocol handlers: mostly payloads, sizes, type, result, and connection/private data.
