# Research: sources/bpf-next/lib/asn1_decoder.c

Source group: `group-003956-8f5e4fa4ebed`
Grouped report: `Docs/researches/groups/group-003956-8f5e4fa4ebed_research.md`

## `sources/bpf-next/lib/asn1_decoder.c`
- Purpose: bytecode-driven ASN.1 BER/DER/CER decoder used with machine/action tables produced by `asn1_compiler`.
- Important symbols: `asn1_op_lengths[]` defines encoded instruction sizes; `asn1_find_indefinite_length()` scans nested indefinite-length objects; `asn1_ber_decoder()` interprets decoder bytecode, tracks constructed-object nesting and jump targets, and dispatches semantic callbacks through `decoder->actions`.
- Execution model: the decoder is effectively a tiny VM. It maintains a constructed-type stack (`cons_*_stack`) and jump stack, advances over encoded tags/lengths, and handles conditional match/skip/jump/action opcodes plus end-of-sequence/set variants.
- Dependencies: `linux/asn1_decoder.h` and `linux/asn1_ber_bytecode.h` define the instruction set and decoder object layout. Action callbacks are external and file-format specific.
- Risks/study notes: explicit limits are documented in-code: `datalen <= 65535`, constructed depth 10, jump depth 10, and no support for long-form tags. Error paths collapse to `-EBADMSG` after internal diagnostics, so callers get a clean parse-failure signal but not a rich structured error.
