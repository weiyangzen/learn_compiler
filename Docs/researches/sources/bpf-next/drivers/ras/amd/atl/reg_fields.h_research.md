# Research: sources/bpf-next/drivers/ras/amd/atl/reg_fields.h

Source group: `group-003120-21dd095f94c5`
Grouped report: `Docs/researches/groups/group-003120-21dd095f94c5_research.md`

## `sources/bpf-next/drivers/ras/amd/atl/reg_fields.h`
- Purpose: central register field catalog for ATL, defining revision-specific `GENMASK`/`BIT` constants used to decode Data Fabric and UMC configuration registers.
- Important symbols: masks for coherent-station IDs, destination fabric IDs, DRAM base/limit/offset fields, interleave mode/address/die/socket fields, hash controls, remap controls, and revision-detection fields.
- The naming convention matters: shared layouts use `DF_` or the earliest matching revision prefix, which keeps decode code in `map.c` and `system.c` readable.
- Dependencies: standard kernel bit macros such as `GENMASK()` and `BIT()`.
- Integration role: nearly every ATL source here consumes these constants through `FIELD_GET()`/`FIELD_PREP()`, so this header is effectively the ABI between ATL logic and hardware register layouts.
- Risks: comments show one apparent typo in the DF3/DF3p5 destination-fabric-id documentation block, but the code-visible masks are what matter. Any incorrect mask here silently corrupts all higher-level decoding.
- Study notes: treat this as the authoritative hardware-layout map for the subset; understanding ATL flow usually means tracing from a helper in `map.c` or `system.c` back to the specific field macro used here.
