# Research: sources/bpf-next/net/nfc/hci/llc.h

Source group: `group-004119-c226849b3474`
Grouped report: `Docs/researches/groups/group-004119-c226849b3474_research.md`

## `sources/bpf-next/net/nfc/hci/llc.h`
- Purpose: internal LLC interface definitions for HCI.
- Important symbols: `struct nfc_llc_ops`, `struct nfc_llc_engine`, `struct nfc_llc`; registration API and conditional SHDLC registration stub.
- Dependencies: uses callback typedefs from `<net/nfc/hci.h>` / `<net/nfc/llc.h>` and SKB types.
- Integration role: formalizes the boundary between HCI core and LLC engine implementations.
- Risks: no reference management or locking semantics are encoded here; users must rely on outer lifecycle rules.
- Study notes: the `rx_headroom`/`rx_tailroom` outputs from `init()` show that LLC engines may impose framing overhead in both directions.
