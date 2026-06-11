# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/ta_ras_if.h

Source group: `group-001360-c62ba804c705`
Grouped report: `Docs/researches/groups/group-001360-c62ba804c705_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/ta_ras_if.h`
- Purpose: TA ABI for RAS management, error injection, block queries, and address translation.
- Important symbols/configuration: `RAS_TA_HOST_IF_VER`, `enum ras_command`, `enum ta_ras_status`, `enum ta_ras_block`, `enum ta_ras_error_type`, `enum ta_ras_address_type`, `struct ta_ras_init_flags`, `struct ta_ras_query_address_input/output`, and `struct ta_ras_shared_memory`.
- Dependencies: standalone wire-format definitions, but clearly paired with PSP/TA RAS code elsewhere.
- Integration role: provides the binary contract for enabling/disabling RAS, injecting errors, and converting MCA<->physical addresses across many hardware blocks.
- Risks: large unions with fixed `reserve_pad[256]` make layout stable but easy to misuse if host/TA versions diverge. Enum values are protocol constants, not arbitrary software enums.
- Study notes: `ta_ras_init_flags` captures topology-sensitive state like `xcc_mask`, `active_umc_mask`, and `nps_mode`; that makes this header relevant to partitioned and multi-die devices.
