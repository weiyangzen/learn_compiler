# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn201/dcn201_opp.c

Source group: `group-001394-ccec15a57d7b`
Grouped report: `Docs/researches/groups/group-001394-ccec15a57d7b_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn201/dcn201_opp.c`
Constructor-only DCN2.01 OPP file that selects a mostly inherited `opp_funcs` table and binds context/register metadata. The vtable uses `opp1_*` for classic formatting/bit-depth operations and `opp2_*` for display pattern generator support. Study note: visible generation-specific behavior is minimal; the file mainly exists to publish the right function table for this IP revision.
