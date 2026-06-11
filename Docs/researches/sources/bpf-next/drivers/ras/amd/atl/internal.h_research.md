# Research: sources/bpf-next/drivers/ras/amd/atl/internal.h

Source group: `group-003119-eb81e2af99aa`
Grouped report: `Docs/researches/groups/group-003119-eb81e2af99aa_research.md`

## `sources/bpf-next/drivers/ras/amd/atl/internal.h`
- Purpose: internal ATL contract header defining revision/mode enums, shared data structures, helpers, and debug wrappers.
- Important symbols: `enum df_revisions`, large `enum intlv_modes`, `struct df_config`, `struct dram_addr_map`, `struct addr_ctx`, and `struct df4p5_denorm_ctx`; exported internal prototypes for access/system/map/translation stages; inline bit helpers `expand_bits()` and `remove_bits()`.
- Dependencies: pulls in Linux bitfield/bitops/RAS and AMD node/NB headers, plus `reg_fields.h`.
- Integration role: central type/config definition point for all ATL source files in this subset.
- Risks: this file encodes many hardware assumptions as enums and masks; mistakes here would systematically corrupt all translations. `INVALID_SPA` and error-return conventions coexist, so consumers must distinguish sentinel values from valid addresses.
- Study notes: use this header as the glossary for ATL. `df_cfg` masks/shifts explain how node/die/socket bits are embedded into coherent-station fabric IDs across the rest of the library.
