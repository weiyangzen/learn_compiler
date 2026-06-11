# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubp/dcn401/dcn401_hubp.h

Source group: `group-001425-57f6994174d6`
Grouped report: `Docs/researches/groups/group-001425-57f6994174d6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubp/dcn401/dcn401_hubp.h`
Purpose: DCN4.0.1 HUBP header defining the enlarged register/field manifest and the DML2-facing API surface.

Important symbols/configuration: `HUBP_3DLUT_FL_REG_LIST_DCN401` enumerates the new 3D LUT registers; `HUBP_MASK_SH_LIST_DCN401` is the full field inventory for DCN4.x and adds MALL prefetch mode, 3D LUT control/config/bias/scale fields, MCACHE split/ID programming, and other new controls. Prototypes expose all DCN401 programming helpers, including new setup, 3D LUT, MCACHE, tiling, viewport, and requestor/deadline entry points.

Dependencies/integration: Includes prior HUBP headers plus `dml2_0/dml21/inc/dml_top_dchub_registers.h`, which is the major new dependency and explains the `*_setup2` interface. This header is the integration boundary between HUBP and DML2-produced register sets.

Risks/study notes: The macro list is materially different from earlier generations, not just additive. It is effectively a hardware schema and any drift from the DML2 register structs or runtime code will break low-level programming.
