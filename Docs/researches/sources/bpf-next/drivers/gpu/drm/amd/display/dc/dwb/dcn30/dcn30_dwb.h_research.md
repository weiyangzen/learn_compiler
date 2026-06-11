# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dwb/dcn30/dcn30_dwb.h

Source group: `group-001420-d27adef62e20`
Grouped report: `Docs/researches/groups/group-001420-d27adef62e20_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dwb/dcn30/dcn30_dwb.h`
Purpose: large hardware description header for DCN3.0 DWB/DWBC/DWBSCL/DWBCP blocks. Important symbols/configuration: register list macros `DWBC_COMMON_REG_LIST_DCN30` and `DWBC_COMMON_MASK_SH_LIST_DCN30`, the enormous `DWBC_REG_FIELD_LIST_DCN3_0`, `struct dcn30_dwbc_registers`, `struct dcn30_dwbc_shift/mask`, backend object `struct dcn30_dwbc`, and all DWB helper prototypes. Dependencies/integration: consumed by both `dcn30_dwb.c` and `dcn30_dwb_cm.c`; it defines the MMIO schema that register helper macros target. Study note: this header is essentially the ABI between generated register headers and handwritten driver logic; field naming consistency is critical.
