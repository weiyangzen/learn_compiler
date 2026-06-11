# Research: sources/bpf-next/drivers/mtd/spi-nor/sfdp.h

Source group: `group-002347-150832895c07`
Grouped report: `Docs/researches/groups/group-002347-150832895c07_research.md`

## `sources/bpf-next/drivers/mtd/spi-nor/sfdp.h`
- Purpose: SFDP/JESD216 constants, table layouts, and bitfield definitions consumed by the parser.
- Important symbols/config: `SFDP_DWORD()` normalizes 1-based spec indexing; `struct sfdp_bfpt` and `struct sfdp_parameter_header` mirror on-wire table layout; `BFPT_DWORD*` masks encode address-byte rules, page size, QER, 4-byte address-mode methods, reset support, 1-1-8/1-8-8 settings, and octal DTR command extension/byte order.
- Dependencies: generic bit macros like `BIT()` and `GENMASK()`.
- Integration role: provides the spec vocabulary that lets `sfdp.c` remain mostly declarative instead of embedding raw bit numbers.
- Risks: these constants effectively define the ABI between parser and SFDP data; any mismatch with the spec produces systematic misconfiguration. The header only includes revisions up to JESD216B for some table-length constants while comments mention rev D BFPT size, so version handling deserves careful reading.
- Study notes: use this alongside `sfdp.c`; most parser branches map directly to one mask or field definition here.
