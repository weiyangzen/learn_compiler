# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn20/dcn20_vmid.c

Source group: `group-001394-ccec15a57d7b`
Grouped report: `Docs/researches/groups/group-001394-ccec15a57d7b_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn20/dcn20_vmid.c`
Programs DCN2 GPUVM page-table context registers and waits for hardware acknowledgement. `dcn20_vmid_setup()` writes start/end logical page numbers, page-table depth/block size, then base address last as required by comments; `dcn20_wait_for_vmid_ready()` polls bit 0 of `PAGE_TABLE_BASE_ADDR_LO32` up to ~50 ms. Risks/study notes: timeout only warns/asserts, there is no recovery path, and sequencing correctness matters because the code intentionally avoids `REG_WAIT` due to missing field granularity.
