# Research: sources/bpf-next/include/keys/rxrpc-type.h

Source group: `group-003739-be2b1a7b9462`
Grouped report: `Docs/researches/groups/group-003739-be2b1a7b9462_research.md`

## `sources/bpf-next/include/keys/rxrpc-type.h`
RxRPC key-type interface and payload definitions. It declares `key_type_rxrpc`, null-key access, RxKAD and RxGK token layouts, token list chaining, raw v1 payload structure, AFS token size limits, and time conversion helpers that clamp to protocol range. Risks/study notes: ticket/key structs use flexible arrays and protocol-sized fields, and the explicit size caps are important when auditing parser robustness.
