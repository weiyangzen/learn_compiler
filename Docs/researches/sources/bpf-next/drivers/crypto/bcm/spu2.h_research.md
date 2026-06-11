# Research: sources/bpf-next/drivers/crypto/bcm/spu2.h

Source group: `group-001224-9d881be293c8`
Grouped report: `Docs/researches/groups/group-001224-9d881be293c8_research.md`

## `sources/bpf-next/drivers/crypto/bcm/spu2.h`
- Purpose: SPU2 wire-format definitions: FMD struct, SPU2-specific cipher/hash enums, return-metadata modes, 64-bit field masks/shifts, payload/status constants, and exported SPU2 entry points.
- Important symbols/configuration: `struct SPU2_FMD` is the fixed metadata block; `SPU2_*` mask macros define the packed control-word ABI; `SPU2_MAX_PAYLOAD` derives from the 32-bit payload-length field.
- Risks/study notes: all control fields are little-endian `u64`, so callers must mask/shift after endian conversion; `SPU2_HEADER_ALLOC_LEN` uses `SPU_REQ_FIXED_LEN` instead of `SPU2_REQ_FIXED_LEN`, which appears to understate the fixed-header size if this macro is consumed elsewhere.
