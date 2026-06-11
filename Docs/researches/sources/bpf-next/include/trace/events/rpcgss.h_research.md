# Research: sources/bpf-next/include/trace/events/rpcgss.h

Source group: `group-003858-9da4b32a80a5`
Grouped report: `Docs/researches/groups/group-003858-9da4b32a80a5_research.md`

## `sources/bpf-next/include/trace/events/rpcgss.h`
Purpose: traces client and server RPCSEC_GSS/GSS-API operations, credential/context lifecycle, sequencing issues, upcalls, and pseudoflavor/mechanism selection. Important symbols/configuration: many `TRACE_DEFINE_ENUM`s export GSS service/status values and pseudoflavors; shared classes attach SUNRPC task or server identity using helpers from `trace/misc/sunrpc.h`; events expose principals, peer addresses, sequence numbers, major/minor status codes, upcall messages/results, and context acceptor data. Dependencies: `linux/tracepoint.h` plus `trace/misc/sunrpc.h` and externally defined SUNRPC/GSS structs. Integration role: main trace ABI for debugging RPCSEC_GSS negotiation and message protection. Risks/study notes: these events expose security-sensitive metadata, and several human-readable string/status mappings are effectively user-tool ABI.
