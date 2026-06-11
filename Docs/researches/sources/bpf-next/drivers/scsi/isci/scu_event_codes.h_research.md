# Research: sources/bpf-next/drivers/scsi/isci/scu_event_codes.h

Source group: `group-003215-9da22c39090b`
Grouped report: `Docs/researches/groups/group-003215-9da22c39090b_research.md`

## `sources/bpf-next/drivers/scsi/isci/scu_event_codes.h`
- Purpose: defines SCU event-code layout, composition/extraction macros, and named event constants for transport, RNC, broadcast, SMU, and scheduler events.
- Important symbols: `scu_get_event_type()`, `scu_get_event_specifier()`, `scu_get_event_code()`; `SCU_EVENT_TL_RNC_SUSPEND_TX`, `SCU_EVENT_TL_RNC_SUSPEND_TX_RX`, `SCU_EVENT_POST_RNC_COMPLETE`, `SCU_EVENT_POST_RNC_INVALIDATE_COMPLETE`, and `SCU_EVENT_POST_RCN_RELEASE` are especially important for RNC state handling.
- Dependencies: uses `u32`-sized bit encodings consistent with the completion/event path in the rest of the driver.
- Integration role: `remote_node_context.c` keys state transitions off these event values; `request.c` also inspects event specifiers for PIO error handling.
- Risks: event names distinguish type-only and full type+specifier matches; callers must choose the right macro. The `SCU_EVENT_POST_RCN_RELEASE` spelling uses `RCN` rather than `RNC`, so code readers need to follow the exact symbol rather than assume consistent naming.
- Study notes: type masks occupy bits 24..27 and specifiers bits 18..23; helpers intentionally preserve those positions instead of always normalizing to small integers.
