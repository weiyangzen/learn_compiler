# Research: sources/bpf-next/tools/firewire/decode-fcp.c

Source group: `group-004417-432078b6e5b9`
Grouped report: `Docs/researches/groups/group-004417-432078b6e5b9_research.md`

## `sources/bpf-next/tools/firewire/decode-fcp.c`
- Purpose: protocol-specific decoder for FireWire FCP/AV/C traffic captured by `nosy-dump`.
- Important symbols: AV/C name tables, `struct avc_opcode_info`, `decode_avc()`, `decode_fcp()`, CSR FCP address constants.
- Dependencies/integration: plugs into `nosy-dump` via `decode_fcp(struct link_transaction *t)` and uses packet structures from `nosy-dump.h`.
- Risks/study notes: decoding is intentionally partial; many opcodes just label names without field extraction. It is a specialized dissector layered on top of generic transaction reassembly.
