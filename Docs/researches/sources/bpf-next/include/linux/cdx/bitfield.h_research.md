# Research: sources/bpf-next/include/linux/cdx/bitfield.h

Source group: `group-003747-57281c885a10`
Grouped report: `Docs/researches/groups/group-003747-57281c885a10_research.md`

## `sources/bpf-next/include/linux/cdx/bitfield.h`
Purpose: bitfield helper DSL for CDX/MCDI protocol words stored as little-endian 32-bit values. Important symbols are `struct cdx_dword`, field metadata macros (`CDX_LOW_BIT`, `CDX_WIDTH`), extraction/insertion helpers, and `CDX_POPULATE_DWORD*` builders. Dependencies are generic kernel `bitfield.h` and endian helpers; integration role is protocol-packing infrastructure for CDX firmware/controller messages. Risk/study note: this is macro-heavy and assumes fields are described elsewhere by `*_LBN`/`*_WIDTH` constants.
