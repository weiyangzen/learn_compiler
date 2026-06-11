# Research: sources/bpf-next/net/dsa/tag_gswip.c

Source group: `group-004057-e9ff3abfef0a`
Grouped report: `Docs/researches/groups/group-004057-e9ff3abfef0a_research.md`

## `sources/bpf-next/net/dsa/tag_gswip.c`
Purpose: DSA tagger for Intel/Lantiq GSWIP V2 PMAC headers.

Important symbols/configuration: TX uses a 4-byte special tag (`GSWIP_TX_HEADER_LEN`) with CPU source ID, ELAN destination group, explicit port-map enable, and destination port mask; RX expects an 8-byte header and extracts source port from byte 7 via `GSWIP_RX_SPPID_MASK`.

Dependencies/integration: straightforward use of `dsa_xmit_port_mask()` and `dsa_conduit_find_user()`, registered as `DSA_TAG_PROTO_GSWIP`.

Risks: asymmetrical TX/RX header lengths reflect hardware behavior and are easy to misuse; receive path assumes switch index 0 and does not mark offload forwarding explicitly.

Study notes: demonstrates a case where `needed_headroom` is sized for RX’s larger header even though TX writes fewer bytes.
