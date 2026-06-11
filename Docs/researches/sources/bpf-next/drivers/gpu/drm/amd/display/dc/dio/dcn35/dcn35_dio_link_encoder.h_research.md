# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn35/dcn35_dio_link_encoder.h

Source group: `group-001396-3e74a3a8b347`
Grouped report: `Docs/researches/groups/group-001396-3e74a3a8b347_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn35/dcn35_dio_link_encoder.h`
Purpose: DCN3.5 link-encoder register/mask header and API. Important symbols: `LINK_ENCODER_MASK_SH_LIST_DCN35` is a large BE-centric field inventory including new clock-gating, DIG FE source selection, and DIO clock-control bits; prototypes expose setup, FGCG control, USB4/DPIA helpers, and DP enable/disable routines. Dependencies/integration: combines inherited DCN30/31/32 types with a much newer register map. Risks/study notes: compared with earlier generations, FE/BE separation is more explicit here; reviewers should read this header first when trying to understand why DCN35 stream and link encoders both manage clock/enable state.
