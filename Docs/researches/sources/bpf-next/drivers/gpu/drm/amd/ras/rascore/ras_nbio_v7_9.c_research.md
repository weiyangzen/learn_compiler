# Research: sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_nbio_v7_9.c

Source group: `group-001609-182bfb5ac1c4`
Grouped report: `Docs/researches/groups/group-001609-182bfb5ac1c4_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_nbio_v7_9.c`
Purpose: NBIO v7.9 register-level handlers for RAS controller interrupts, ATHUB fatal-event interrupts, and memory-partition mode reads. Important symbols: `nbio_v7_9_handle_ras_controller_intr_no_bifring`, `nbio_v7_9_handle_ras_err_event_athub_intr_no_bifring`, `nbio_v7_9_get_memory_partition_mode`, `ras_nbio_v7_9`; depends on SOC15 register access macros and `ras_core_handle_fatal_error`; integration role is the concrete hardware implementation behind generic NBIO callbacks; risks: controller interrupt handling is explicitly `TODO`, and `get_memory_partition_mode` returns `ffs(mem_mode)`, so a zero register yields `0` rather than a valid NPS enum.
