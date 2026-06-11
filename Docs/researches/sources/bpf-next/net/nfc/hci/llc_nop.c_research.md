# Research: sources/bpf-next/net/nfc/hci/llc_nop.c

Source group: `group-004119-c226849b3474`
Grouped report: `Docs/researches/groups/group-004119-c226849b3474_research.md`

## `sources/bpf-next/net/nfc/hci/llc_nop.c`
- Purpose: passthrough LLC engine with no framing, negotiation, or buffering logic.
- Important symbols: `struct llc_nop`; `llc_nop_init`; direct forwarders `llc_nop_rcv_from_drv` and `llc_nop_xmit_from_hci`; registration entry `nfc_llc_nop_register`.
- Dependencies: depends only on caller-provided HCI/driver callbacks.
- Integration role: simplest transport option when the underlying driver already presents HCP-ready frames.
- Risks: no fault recovery, sequencing, or flow control; all correctness is delegated to the transport/driver beneath it.
- Study notes: useful baseline when comparing with SHDLC’s much heavier state machine.
