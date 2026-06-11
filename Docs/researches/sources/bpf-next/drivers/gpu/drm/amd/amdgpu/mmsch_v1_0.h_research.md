# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/mmsch_v1_0.h

Source group: `group-001352-abc599e23d42`
Grouped report: `Docs/researches/groups/group-001352-abc599e23d42_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/mmsch_v1_0.h`
Purpose: ABI-style definitions for MMSCH v1.0 firmware init tables and command encoding. Important symbols: `MMSCH_VERSION`; command enums (`DIRECT_REG_WRITE`, `DIRECT_REG_POLLING`, `DIRECT_REG_READ_MODIFY_WRITE`, `INDIRECT_REG_WRITE`, `END`); init headers `mmsch_v1_0_init_header`, `mmsch_v1_1_init_header`; bitfield command headers; inline insertion helpers plus convenience macros that append encoded commands to a `uint32_t *init_table` and advance `table_size`. Dependencies: callers must supply stack objects like `direct_wt` and state variables `init_table`, `table_size`; `memcpy` is used for packed command emission. Integration role: shared binary-tooling format layer for building scheduler microcode command streams. Risks: bitfield layout is compiler/ABI sensitive in theory; macros assume local variable names and side effects, so misuse is easy; no explicit command type assignment occurs in the helpers shown, implying callers must preset `cmd_header.command_type` or rely on zeroed templates elsewhere. Study notes: later MMSCH headers preserve the same table-building pattern with version-specific headers.
