# Research: sources/bpf-next/net/netfilter/xt_esp.c

Source group: `group-004116-c7d20a678715`
Grouped report: `Docs/researches/groups/group-004116-c7d20a678715_research.md`

## `sources/bpf-next/net/netfilter/xt_esp.c`
- Purpose: `esp` match for IPsec ESP SPI ranges.
- Key symbols: `spi_match()` compares `ntohl(eh->spi)` against configured min/max and inversion; `esp_mt()` rejects fragments and marks tiny/truncated packets as `hotdrop`.
- Dependencies/integration: protocol-locked to `IPPROTO_ESP` for IPv4 and IPv6.
- Risks/study notes: narrow, header-only parser; correctness hinges on transport header offset being valid from xtables core.
