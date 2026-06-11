# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dc_helper.c

Source group: `group-001388-0f00c2b87912`
Grouped report: `Docs/researches/groups/group-001388-0f00c2b87912_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dc_helper.c`
- Purpose: generic low-level register helper implementation for direct MMIO and DMUB-offloaded register sequences.
- Important symbols/config: `generic_reg_update_ex`, `generic_reg_set_ex`, `generic_reg_get{,2..8}`, `generic_reg_wait`, indirect register helpers, and gather/execute APIs `reg_sequence_start_gather`, `reg_sequence_start_execute`, `reg_sequence_wait_done`; DMUB paths use `struct dc_reg_helper_state` command packing for read-modify-write, burst-write, and reg-wait commands.
- Dependencies/integration/risk: depends on Linux delay APIs, `dm_services.h`, `dc_dmub_srv.h`, and `reg_helper.h`; this is a core plumbing layer under register macros used across the display stack. Visible risks: return values change meaning under offload mode (`generic_reg_set_ex` can return a packed-boolean success value, not a register value), and correctness depends on callers not relying on synchronous readback while `gather_in_progress` is active.
