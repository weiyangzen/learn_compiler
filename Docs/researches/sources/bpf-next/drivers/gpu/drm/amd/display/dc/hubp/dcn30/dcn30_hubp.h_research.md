# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubp/dcn30/dcn30_hubp.h

Source group: `group-001425-57f6994174d6`
Grouped report: `Docs/researches/groups/group-001425-57f6994174d6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubp/dcn30/dcn30_hubp.h`
Purpose: DCN3.0 HUBP interface/metadata header. It extends earlier HUBP generations by defining the register list, mask/shift field inventory, and the public function prototypes used by later implementations.

Important symbols/configuration: `HUBP_REG_LIST_DCN30` adds `DCN_DMDATA_VM_CNTL`; `HUBP_MASK_SH_LIST_DCN30_BASE` and especially `HUBP_MASK_SH_LIST_DCN30` enumerate the DCN3.0 register fields for blanking, tiling, pitches, flips, viewporting, DCC/TMZ, requestor/TTU/DLG timing, cursor, DMData, VM aperture, and readback. Exported entry points include `hubp3_construct`, `hubp3_program_surface_flip_and_addr`, `hubp3_program_surface_config`, `hubp3_setup`, `hubp3_dcc_control`, `hubp3_init`, `hubp3_clear_tiling`, and readback helpers.

Dependencies/integration: Pulls in `dcn20_hubp.h` and `dcn21_hubp.h`, so DCN3.0 is layered on the older `dcn20_hubp` object model and reused helper APIs. Later generations in this prompt reuse these function prototypes directly instead of redefining the full behavior.

Risks/study notes: This file is almost entirely macro inventory, so correctness depends on exact correspondence between field lists and the real register specs. It is central ABI-like glue for register programming; any missing/misordered field macro can silently break `REG_UPDATE`/`REG_GET` code in downstream `.c` files.
