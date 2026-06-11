# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn36/dcn36_resource.h

Source group: `group-001445-bb4404952fe5`
Grouped report: `Docs/researches/groups/group-001445-bb4404952fe5_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn36/dcn36_resource.h`
- Purpose: public header for DCN 3.6 resources plus the DCN36 HWSEQ register-list macro.
- Important symbols: `struct dcn36_resource_pool`, `TO_DCN36_RES_POOL`, and `dcn36_create_resource_pool()` mirror the DCN351 header; external DML model symbols are `dcn3_6_ip` and `dcn3_6_soc`.
- HWSEQ content: `HWSEQ_DCN36_REG_LIST()` enumerates the runtime register set for the hardware sequencer, including timer, power-gating, pixel-rate, CRC, DTO, and DMU clock-control registers.
- Dependencies/integration: includes `core_types.h`; the HWSEQ macro is consumed by `dcn36_resource.c` to populate `hwseq_reg` and pair it with the DCN36 mask list.
- Risks/study notes: this header is where the 3.6-specific HWSEQ surface area becomes explicit. Compared with 3.5.1, the exposed macro is the clearest visible ASIC delta in this prompt.
