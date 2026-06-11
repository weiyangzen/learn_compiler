# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn20/dcn20_dwb.h

Source group: `group-001394-ccec15a57d7b`
Grouped report: `Docs/researches/groups/group-001394-ccec15a57d7b_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn20/dcn20_dwb.h`
This header is the hardware-description layer for DCN2 DWB/CNV/WBSCL: large macros enumerate registers, shifts, masks, and exported helper prototypes for scaler programming. It defines the `dcn20_dwbc` container and the field inventory that `REG_UPDATE/GET` calls depend on. Study note: because the scaler and CNV feature set is much larger than DCN1, this header effectively documents the software-visible DWB register ABI for DCN2.
