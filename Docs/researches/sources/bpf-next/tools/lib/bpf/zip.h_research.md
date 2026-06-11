# Research: sources/bpf-next/tools/lib/bpf/zip.h

Source group: `group-004428-638999740912`
Grouped report: `Docs/researches/groups/group-004428-638999740912_research.md`

## `sources/bpf-next/tools/lib/bpf/zip.h`
- Purpose: public declaration for the small ZIP reader.
- Important symbols: opaque `struct zip_archive`, `struct zip_entry`, and open/close/find APIs.
- Integration role: lets callers request an entry by name and receive direct pointers into the mmapped archive plus compression metadata.
- Study notes: `zip_entry.name` is not NUL-terminated; `compression` is reported but no decompression API exists here.
