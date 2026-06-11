# Research: sources/bpf-next/include/keys/asymmetric-parser.h

Source group: `group-003739-be2b1a7b9462`
Grouped report: `Docs/researches/groups/group-003739-be2b1a7b9462_research.md`

## `sources/bpf-next/include/keys/asymmetric-parser.h`
Registration interface for asymmetric key parsers in the Linux key subsystem. `struct asymmetric_key_parser` holds linkage, module ownership, name, and a `parse()` callback expected to return `EBADMSG` for unrecognized blobs; helper APIs register/unregister parsers. Integration role is key instantiation-time format probing, and the main study point is the parser contract around `struct key_preparsed_payload`.
