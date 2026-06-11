# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn20/dcn20_resource.h

Source group: `group-001441-e2c6525b7ab9`
Grouped report: `Docs/researches/groups/group-001441-e2c6525b7ab9_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn20/dcn20_resource.h`
- Purpose: public interface for the DCN2.0 resource backend.
- Important symbols/config: `TO_DCN20_RES_POOL()` provides the typed cast from generic `resource_pool`; `struct dcn20_resource_pool` is just a thin wrapper around `resource_pool`.
- Exported data: exposes mutable DML/IP/SOC globals (`dcn2_0_ip`, `dcn2_0_nv14_ip`, `dcn2_0_soc`, `dcn2_0_nv14_soc`, `dcn2_0_nv12_soc`) used when constructing bandwidth models.
- Exported APIs: creation/destruction helpers for most DCN2 blocks, bandwidth validation entry points, DSC acquire/release helpers, pipe split helpers, pixel clock parameter builder, and stream-to-context mapping helpers.
- Integration role: this header is the shared contract reused by later generations (`dcn201`, `dcn21`, `dcn30`) for common DCN2-era helpers rather than duplicating signatures.
- Dependencies: includes `core_types.h` plus `dml/dcn20/dcn20_fpu.h`, so users inherit DML-facing types such as `display_e2e_pipe_params_st`.
- Risks/study notes: the header exposes a broad helper surface and mutable global model structs, which increases coupling between generations and makes ABI assumptions around DML structs visible outside the implementation file.
