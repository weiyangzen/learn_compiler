# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn42/dcn42_dio_link_encoder.h

Source group: `group-001397-4dcb9f1f6a76`
Grouped report: `Docs/researches/groups/group-001397-4dcb9f1f6a76_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn42/dcn42_dio_link_encoder.h`
- Purpose/integration: DCN42 link encoder declarations and the mask/shift list for BE/DP/AUX/HPD/DIO clock control registers consumed by the implementation and shared helpers.
- Key symbols/deps: `LINK_ENCODER_MASK_SH_LIST_DCN42(mask_sh)` includes DIG BE control, DP training/FEC/MST fields, AUX timing, HPD toggles, and DIO clock gating; prototypes export constructor and HPD operations.
- Risks/study notes: like other mask headers, this is register-contract metadata; if a shared helper starts touching a field not listed here, compilation may still succeed elsewhere but runtime register macros for DCN42 will be incomplete.
