# Research: sources/bpf-next/include/dt-bindings/reset/hisi,hi6220-resets.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/reset/hisi,hi6220-resets.h`
Purpose: Hi6220 reset constants spanning peripheral reset registers plus media/AO blocks. Important symbols: many `PERIPH_RST*` values encoded as register-bank-prefixed hex-like IDs, plus `MEDIA_*` and `AO_*` indices. Dependencies: none. Integration: DTS/reset drivers use these values to target reset bits across multiple reset domains. Risks/study: IDs like `0x300` are composite encodings of bank and bit rather than small dense integers.
