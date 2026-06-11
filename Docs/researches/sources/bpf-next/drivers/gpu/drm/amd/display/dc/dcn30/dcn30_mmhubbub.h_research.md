# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn30/dcn30_mmhubbub.h

Source group: `group-001394-ccec15a57d7b`
Grouped report: `Docs/researches/groups/group-001394-ccec15a57d7b_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn30/dcn30_mmhubbub.h`
Header contains the large DCN3 MMHubbub/MCIF register inventory, mask lists, field lists, and `dcn30_mmhubbub` container. It extends DCN2 writeback metadata with high-address registers, warmup control, and DRAM-speed-change timing fields. Study note: because this header bridges both `MCIF_WB` and `MMHUBBUB` namespaces, it is central to understanding how writeback buffer management moved deeper into the memory hub on DCN3.
