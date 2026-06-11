# Research: sources/bpf-next/include/net/phonet/pep.h

Source group: `group-003838-6a3314740f0e`
Grouped report: `Docs/researches/groups/group-003838-6a3314740f0e_research.md`

## `sources/bpf-next/include/net/phonet/pep.h`
- Purpose: definitions for Phonet Pipe End Point sockets and in-band pipe protocol messages.
- Important symbols: `struct pep_sock` extends `pn_sock` with listener/connected state, credits, flow control, and pipe identifiers; `struct pnpipehdr` is the protocol header; enums define pipe messages, statuses, errors, states, sub-block types, and flow-control models.
- Dependencies: `sk_buff`, base Phonet definitions from `phonet.h`.
- Integration role: backs Phonet stream-style pipe endpoints, including control request queuing and credit-based flow control.
- Risks/study notes: `pep_sock` mixes listening and connected data in one struct; `PNPIPE_CTRLREQ_MAX` and credit counters suggest tight queueing semantics; wire message IDs are protocol-critical.
