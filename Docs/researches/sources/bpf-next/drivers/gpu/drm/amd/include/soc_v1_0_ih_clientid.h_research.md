# Research: sources/bpf-next/drivers/gpu/drm/amd/include/soc_v1_0_ih_clientid.h

Source group: `group-001577-457f86c7b7a1`
Grouped report: `Docs/researches/groups/group-001577-457f86c7b7a1_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/soc_v1_0_ih_clientid.h`
- Purpose: declares interrupt-handler client IDs for SoC v1.0 and an external lookup table for names.
- Important symbols:
  - `extern const char *soc_v1_0_ih_clientid_name[];`: string table defined elsewhere.
  - `enum soc_v1_0_ih_clientid`: sparse numeric IDs for blocks like `IH`, `ATHUB`, `BIF`, `RLC`, `GFX`, `VCN`, `VMC`, `DF`, `LSDMA`, `MP0`, `MP1`.
  - `SOC_V1_0_IH_CLIENTID_MAX`: sentinel/count-style terminator, not a real client ID.
- Dependencies: consumers depend on a matching definition of `soc_v1_0_ih_clientid_name[]`; this header alone does not guarantee array size or completeness.
- Integration role: provides the decode table for interrupt source attribution in logging, debug, and interrupt dispatch paths.
- Risks:
  - Enum values are sparse; code must not assume dense indexing unless the external name array is built to match holes.
  - `..._MAX` may be misread as highest valid ID rather than sentinel.
  - `SOC_V1_0_IH_CLIENTID_nHT = 0X1c` is functionally fine but stylistically inconsistent.
- Study notes: useful to pair with IRQ decode/reporting code to see whether IDs are used as direct array indexes or via switch statements.
