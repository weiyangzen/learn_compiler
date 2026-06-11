# Research: sources/bpf-next/drivers/misc/altera-stapl/altera-comp.c

Source group: `group-002300-7114e6023942`
Grouped report: `Docs/researches/groups/group-002300-7114e6023942_research.md`

## `sources/bpf-next/drivers/misc/altera-stapl/altera-comp.c`
Purpose: decompressor for packed/compressed Boolean-array data embedded in Altera JAM/STAPL bytecode.
Important symbols: `altera_bits_req()` computes bit-width for match offsets; `altera_read_packed()` consumes bit-packed input; `altera_shrink()` reconstructs literal/match-copy streams.
Dependencies: `altera-exprt.h` export declaration and kernel integer types.
Integration role: used by the interpreter when symbol table entries mark Boolean arrays as compressed.
Risks: decompression trusts the encoded stream heavily; `out[i - offset]` assumes valid backreferences; `in_length` is accepted but not used for bounds checking, so malformed input relies on higher-level file validation.
Study notes: format is LZ-style with 3-byte literal blobs and variable-width backward offsets; version affects `match_data_length`.
