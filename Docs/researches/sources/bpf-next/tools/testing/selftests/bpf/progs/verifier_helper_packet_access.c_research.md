# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_helper_packet_access.c

Source group: `group-004599-31e46c38ca6f`
Grouped report: `Docs/researches/groups/group-004599-31e46c38ca6f_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_helper_packet_access.c`
- Purpose: tests passing packet pointers into helpers, including required range proofs and helper suitability.
- Important symbols/config: XDP tests 1-5 and TC tests 6-21 cover checked/unchecked packet pointers, variable offsets, bad ranges, unsuitable helpers (`bpf_skb_store_bytes`, `bpf_skb_load_bytes`), suitable helper `bpf_csum_diff`, and packet-end misuse.
- Dependencies/integration: uses XDP and TC ctx packet fields plus map helpers for a neutral packet-consuming helper call.
- Risks/study notes: unlike direct packet access tests, this file focuses on helper argument acceptance for `PTR_TO_PACKET`. Helper prototype matters: some helpers are forbidden to receive packet pointers even when bounds are proven.
