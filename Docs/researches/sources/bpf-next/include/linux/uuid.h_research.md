# Research: sources/bpf-next/include/linux/uuid.h

Source group: `group-003822-29b0ceb23dad`
Grouped report: `Docs/researches/groups/group-003822-29b0ceb23dad_research.md`

## `sources/bpf-next/include/linux/uuid.h`
Purpose: in-kernel UUID/GUID types, constructors, helpers, and parsers. Important symbols: `guid_t`, `uuid_t`, `GUID_INIT`, `UUID_INIT`, equality/copy/import/export/null-check helpers, parser/generator prototypes, index tables. Dependencies: string/memcpy/memcmp and base types. Integration role: common binary representation layer for firmware tables, protocols, and APIs that need either GUID byte order or RFC UUID byte order. Risks: `GUID_INIT` and `UUID_INIT` intentionally encode different byte orders; mixing them is a classic bug. Study notes: `guid_*` corresponds to little-endian GUID layout common in ACPI/EFI, while `uuid_*` uses canonical network-order layout.
