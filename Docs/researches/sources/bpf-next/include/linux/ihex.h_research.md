# Research: sources/bpf-next/include/linux/ihex.h

Source group: `group-003764-39d37037f048`
Grouped report: `Docs/researches/groups/group-003764-39d37037f048_research.md`

## `sources/bpf-next/include/linux/ihex.h`
- Purpose: compact binary Intel HEX firmware record format and validation helpers for in-kernel firmware loading.
- Important symbols: packed `struct ihex_binrec`, `ihex_binrec_size()`, `__ihex_next_binrec()`, `ihex_next_binrec()`, `ihex_validate_fw()`, `request_ihex_firmware()`.
- Dependencies/integration: depends on firmware loader and device logging. Designed so drivers can iterate records without parsing ASCII Intel HEX.
- Risks: record walking relies on 4-byte alignment padding and a zero-length terminator record. `ihex_validate_fw()` is the safety gate preventing out-of-bounds iteration.
- Study notes: useful when a driver needs ordered sparse-address firmware chunks rather than one contiguous blob.
