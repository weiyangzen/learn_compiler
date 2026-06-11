# Research: sources/binutils-gdb/include/mach-o/codesign.h

Source group: `group-000483-4cc5ad98f8fb`
Grouped report: `Docs/researches/groups/group-000483-4cc5ad98f8fb_research.md`

## `sources/binutils-gdb/include/mach-o/codesign.h`
- Purpose: declares Mach-O code-signing blob magic constants and code directory layouts.
- Important symbols/config: magic constants like `BFD_MACH_O_CS_MAGIC_CODEDIRECTORY`; paired external/internal structs `mach_o_codesign_codedirectory_external_v1` and `_v1`; hash type constants `BFD_MACH_O_CS_HASH_*`.
- Dependencies/integration: external struct stores fields as raw big-endian byte arrays; internal struct is host-decoded. BFD readers likely translate between them when parsing embedded signatures.
- Risks: endianness is explicit and easy to mishandle; structs only cover v1 code directory fields visible here, so later format revisions require care.
- Study notes: view this as another on-disk schema header; the dual-struct pattern mirrors other BFD external/internal decode layers.
