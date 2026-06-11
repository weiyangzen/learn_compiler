# Research: sources/bpf-next/drivers/net/ethernet/sfc/efx_common.h

Source group: `group-002637-e2bd55975c64`
Grouped report: `Docs/researches/groups/group-002637-e2bd55975c64_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/efx_common.h`
- Purpose: declarations and small inlines for common driver lifecycle, reset, scheduling, MTU/features, and representor helpers.
- Key symbols: size constants for DMA/event queues; `EFX_ASSERT_RESET_SERIALISED`; `efx_check_disabled()`; `efx_schedule_channel()` / `efx_schedule_channel_irq()`.
- Dependencies: depends on common driver structs and optional MCDI logging configuration.
- Integration role: shared header for the operational core in `efx_common.c`.
- Risks: `EFX_ASSERT_RESET_SERIALISED` is advisory and RTNL-based; misuse outside the expected state machine will not be caught in non-debug builds.
- Study notes: the inline helpers here define several important concurrency assumptions used by the rest of the driver.
