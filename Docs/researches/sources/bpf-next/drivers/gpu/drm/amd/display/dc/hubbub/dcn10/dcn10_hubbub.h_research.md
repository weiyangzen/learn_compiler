# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubbub/dcn10/dcn10_hubbub.h

Source group: `group-001422-d29ae37ef05f`
Grouped report: `Docs/researches/groups/group-001422-d29ae37ef05f_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubbub/dcn10/dcn10_hubbub.h`
- Purpose: declares the DCN1 HUBBUB register table, field metadata, concrete struct, and helper prototypes.
- Important symbols: huge `struct dcn_hubbub_registers`; macro families `HUBBUB_REG_LIST_*`, `HUBBUB_MASK_SH_LIST_*`, and field-list macros that feed ASIC register tables; `struct dcn10_hubbub` stores register metadata, watermark cache, and debug index.
- Dependencies: includes `core_types.h` and `dchubbub.h`; uses a large set of register field macros.
- Integration role: foundational HUBBUB type/metadata header reused by later DCN generations via extension.
- Risks/study notes: this header is effectively the ABI contract between generic HUBBUB code and per-ASIC register packs; the mask struct ends with `URGENT_ZERO_SIZE_REQ_EN` as `uint8_t`, unlike most mask fields which are `uint32_t`.
