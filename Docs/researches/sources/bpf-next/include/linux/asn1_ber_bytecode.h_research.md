# Research: sources/bpf-next/include/linux/asn1_ber_bytecode.h

Source group: `group-003741-6abdc1c8b840`
Grouped report: `Docs/researches/groups/group-003741-6abdc1c8b840_research.md`

## `sources/bpf-next/include/linux/asn1_ber_bytecode.h`
- Purpose: internal bytecode definitions for the kernel ASN.1 BER/DER/CER parser state machine.
- Important symbols: `asn1_action_t`, `struct asn1_decoder`, `enum asn1_opcode` with match/action/jump/end/return opcodes, helper macros `_tag`, `_tagn`, `_jump_target`, `_action`.
- Dependencies/integration: depends on `asn1.h`; generated decoders provide `machine` bytecode and `actions` tables consumed by `asn1_ber_decoder()`.
- Risks/study notes: opcode encoding is compact and non-obvious; semantics such as “odd-numbered slots are OR_SKIP” matter for reading generated tables. ABI is internal to the decoder generator/runtime, not a public external format.
