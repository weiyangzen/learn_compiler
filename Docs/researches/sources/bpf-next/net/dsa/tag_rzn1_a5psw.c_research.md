# Research: sources/bpf-next/net/dsa/tag_rzn1_a5psw.c

Source group: `group-004057-e9ff3abfef0a`
Grouped report: `Docs/researches/groups/group-004057-e9ff3abfef0a_research.md`

## `sources/bpf-next/net/dsa/tag_rzn1_a5psw.c`
Purpose: Renesas RZ/N1 A5PSW tagger using an 8-byte struct-like header between source MAC and EtherType.

Important symbols/configuration: `struct a5psw_tag` has four 16-bit fields; TX pads frames, inserts `ETH_P_DSA_A5PSW`, sets force-forward in `ctrl_data`, and writes destination port mask into `ctrl_data2_lo`. RX validates tag marker, extracts port from `ctrl_data`, strips header, and marks forwarded traffic.

Dependencies/integration: DSA etype-header helpers, `FIELD_PREP/GET`, `dsa_conduit_find_user()`.

Risks: TX writes port info in `ctrl_data2_lo` while RX reads port from `ctrl_data`, matching the comment that the same field macro is reused in both directions but making the bidirectional format asymmetric and easy to misread.

Study notes: good case for inspecting the vendor hardware manual if behavior needs modification.
