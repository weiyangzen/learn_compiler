# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn32/dcn32_dio_stream_encoder.h

Source group: `group-001396-3e74a3a8b347`
Grouped report: `Docs/researches/groups/group-001396-3e74a3a8b347_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn32/dcn32_dio_stream_encoder.h`
Purpose: DCN3.2 stream-encoder mask header plus minimal constructor prototypes. Important symbols: `SE_COMMON_MASK_SH_LIST_DCN32` includes DP per-cycle mode, FIFO control, symclk status, metadata, and generic-packet fields; prototypes expose construction, FIFO enable, and DP unblank. Dependencies/integration: layered on DCN20 stream encoder and DCN30 AFMT/VPG. Risks/study notes: visible text ends the giant macro without a trailing `\` after the last entry, which is correct only if the macro intentionally terminates there; maintainers must edit this carefully because one misplaced continuation breaks many generated accessors.
