# Research: sources/bpf-next/include/net/mpls.h

Source group: `group-003836-88ddb9767cdb`
Grouped report: `Docs/researches/groups/group-003836-88ddb9767cdb_research.md`

## `sources/bpf-next/include/net/mpls.h`
Purpose: tiny MPLS wire-format helper header. Key symbols are `MPLS_HLEN`, `struct mpls_shim_hdr`, `eth_p_mpls()`, `mpls_hdr()`, and `mpls_entry_encode()`. Dependencies are Ethernet/MPLS UAPI and skb helpers; integration role is packet parsing/encoding glue for MPLS-aware code. Risks/study notes: `mpls_entry_encode()` assumes caller provides already-valid label/TTL/TC values and does no range checking.
