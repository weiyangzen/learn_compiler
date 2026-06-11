# Research: sources/bpf-next/block/partitions/efi.h

Source group: `group-000966-d5e349ffd190`
Grouped report: `Docs/researches/groups/group-000966-d5e349ffd190_research.md`

## `sources/bpf-next/block/partitions/efi.h`
- Purpose: declares GPT/PMBR constants and packed on-disk structs for the EFI parser.
- Important symbols: GUID constants for common partition types, `gpt_header`, `gpt_entry`, `gpt_mbr_record`, `legacy_mbr`, `GPT_*` constants.
- ABI/binary relevance: all structs are packed and endian-qualified because the parser reads raw logical blocks directly into them.
- Dependencies: EFI GUID types and generic kernel type headers.
- Study notes: `gpt_entry_attributes` uses C bitfields, so consumers should treat it as parser-local layout rather than a general serialization API; `GPT_HEADER_SIGNATURE` and entry size constants are central to validation in `efi.c`.
