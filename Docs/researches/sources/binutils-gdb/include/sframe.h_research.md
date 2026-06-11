# Research: sources/binutils-gdb/include/sframe.h

Source group: `group-000491-9471633db522`
Grouped report: `Docs/researches/groups/group-000491-9471633db522_research.md`

## `sources/binutils-gdb/include/sframe.h`
- Purpose: binary format specification header for SFrame sections.
- Important symbols: version/magic/constants; header struct `sframe_header`; v2/v3 function descriptor structs; FRE structs for 1/2/4-byte address encodings; numerous macros for packing/unpacking function info, FRE info, flexible-FDE control words, and s390x-specific offset encodings.
- Format model: section = preamble/header + FDEs + FRE blob; FDEs describe function ranges and FRE encoding type; FREs encode CFA/FP/RA recovery state compactly.
- Integration role: low-level contract shared by encoder, decoder, assembler, linker, and unwinder code; `ATTRIBUTE_PACKED` usage makes on-disk layout explicit.
- Risks/study notes: versioning is nontrivial: V3 splits descriptor index/attributes and repurposes terminology from “offsets” to “data words”; many macros preserve historical V1/V2 names for compatibility, which increases conceptual load; s390x encodes register numbers in low-bit-tagged “offsets,” easy to mishandle if treated as plain signed offsets.
