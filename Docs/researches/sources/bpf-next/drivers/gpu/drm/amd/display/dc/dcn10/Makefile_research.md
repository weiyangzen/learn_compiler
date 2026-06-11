# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn10/Makefile

Source group: `group-001394-ccec15a57d7b`
Grouped report: `Docs/researches/groups/group-001394-ccec15a57d7b_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn10/Makefile`
Build fragment for DCN1.0 that contributes `dcn10_ipp.o`, `dcn10_hw_sequencer_debug.o`, and `dcn10_cm_common.o` into `AMD_DISPLAY_FILES`. Integration is purely through the AMD DAL make variables `AMDDALPATH` and `AMD_DAL_DCN10`. Study note: the directory contains more source files in this prompt than this makefile lists, so some DCN10 components are either built elsewhere or not part of this specific object list.
