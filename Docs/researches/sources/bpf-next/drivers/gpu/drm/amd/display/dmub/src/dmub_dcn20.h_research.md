# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn20.h

Source group: `group-001448-d09fea3756f6`
Grouped report: `Docs/researches/groups/group-001448-d09fea3756f6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn20.h`
Purpose: declares the DCN2.0 register inventory, field inventory, reg-table structs, and function prototypes used by `dmub_dcn20.c` and later ASIC variants. Important symbols are the `DMUB_COMMON_REGS()` / `DMUB_COMMON_FIELDS()` macro tables, `struct dmub_srv_common_regs`, and the exported prototypes such as reset/window/mailbox/GPINT helpers. Dependencies are `dmub_cmd.h` and a forward declaration of `struct dmub_srv`; integration role is to turn macro-generated register metadata into a reusable hardware abstraction surface. Risk/study notes: the macro tables are the real source of truth and must stay aligned with register access code; this header also declares `dmub_dcn20_use_cached_trace_buffer()` but no implementation is visible in this subset.
