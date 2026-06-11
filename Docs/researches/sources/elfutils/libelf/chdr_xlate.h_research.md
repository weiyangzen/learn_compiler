# Research: sources/elfutils/libelf/chdr_xlate.h

Source group: `group-004714-ac5f4814affd`
Grouped report: `Docs/researches/groups/group-004714-ac5f4814affd_research.md`

## `sources/elfutils/libelf/chdr_xlate.h`
Implements full-section translation helpers for compressed sections by memmoving the entire payload and endian-translating only the leading `Elf{32,64}_Chdr`. Its role is narrow but ABI-relevant: compressed data bytes are preserved verbatim, only the header is converted.
