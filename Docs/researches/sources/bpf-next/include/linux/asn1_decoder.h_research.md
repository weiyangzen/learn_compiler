# Research: sources/bpf-next/include/linux/asn1_decoder.h

Source group: `group-003741-6abdc1c8b840`
Grouped report: `Docs/researches/groups/group-003741-6abdc1c8b840_research.md`

## `sources/bpf-next/include/linux/asn1_decoder.h`
- Purpose: external entry point for executing ASN.1 BER decoder bytecode.
- Important symbols: forward declaration `struct asn1_decoder` and `asn1_ber_decoder()`.
- Dependencies/integration: paired with bytecode/action tables from `asn1_ber_bytecode.h`.
- Risks/study notes: this header is intentionally minimal; all interesting behavior lives in the generated machine and action callbacks.
