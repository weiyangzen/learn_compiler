# Research: sources/bpf-next/net/nfc/llcp.h

Source group: `group-004119-c226849b3474`
Grouped report: `Docs/researches/groups/group-004119-c226849b3474_research.md`

## `sources/bpf-next/net/nfc/llcp.h`
- Purpose: shared LLCP state, socket, and protocol definitions for the NFC LLCP subsystem.
- Important symbols: `enum llcp_state`; local/socket structs `nfc_llcp_local` and `nfc_llcp_sock`; SAP space constants; LLCP PDU/TLV type constants; socket list wrappers; exported helper prototypes for socket, TLV, and command paths.
- Dependencies: assumes Linux socket infrastructure, NFC core device types, timers/workqueues, and SKB queues.
- Integration role: this is the cross-file data model for LLCP core, command handling, and socket implementation.
- Risks: several ownership-heavy fields (`local`, `dev`, accept queues, pending SDREQs) span multiple files; reasoning about lifetime requires following `kref`, `nfc_get_device`, and socket reference handling in the implementation files.
- Study notes: the distinctions between WKS, SDP, and local SAP ranges are foundational for understanding bind/connect and service discovery behavior.
