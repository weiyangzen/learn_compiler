# Research: sources/bpf-next/drivers/media/i2c/ccs/ccs-data-defs.h

Source group: `group-002132-967440d3089d`
Grouped report: `Docs/researches/groups/group-002132-967440d3089d_research.md`

## `sources/bpf-next/drivers/media/i2c/ccs/ccs-data-defs.h`
- Binary on-disk format definition for CCS static-data firmware blobs. It describes packed headers, length encodings, block IDs, rule payloads, FFD records, PDAF layouts, and the end marker.
- Important protocol pieces: top 2 bits of the length byte select 1/2/3-byte length forms; the first block also carries the static-data format version in `id >> 5`; block IDs cover version info, read-only registers, manufacturer registers, rule-based blocks, PDAF pixel locations, license text, and end block.
- Register blocks have three compact encodings (`REGS`, `REGS2`, `REGS3`) for incremental or absolute 16-bit addresses plus inline value bytes; parser behavior depends on the `*_SEL_*` and `*_LEN_*` masks here.
- Frame-format-descriptor and PDAF structs are the wire equivalents of the richer in-memory objects from `ccs-data.h`; they are consumed by `ccs-data.c`.
- Integration role: this header is the parser’s ABI contract. Any firmware generator and parser must stay in lockstep with these packed layouts and numeric IDs.
- Risks/study notes: the file intentionally encodes ABI-level details and should not be hand-edited casually; `CCS_DATA_BLOCK_FFD_PIXELCODE_ORIGINAL_ORDER_PDAF` and `..._VENDOR_PDAF` share value `41`, so consumers must treat that aliasing carefully.
