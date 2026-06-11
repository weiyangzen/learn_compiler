# Research: sources/bpf-next/include/linux/arm_sdei.h

Source group: `group-003741-6abdc1c8b840`
Grouped report: `Docs/researches/groups/group-003741-6abdc1c8b840_research.md`

## `sources/bpf-next/include/linux/arm_sdei.h`
- Purpose: API for ARM Software Delegated Exception Interface event registration, enable/disable, GHES hookup, and arch-side dispatch.
- Important symbols: callback type `sdei_event_callback`, registration functions, local CPU mask/unmask helpers, `struct sdei_registered_event`, `sdei_event_handler()`, `sdei_api_event_context()`, and `sdei_arch_get_entry_point` override macro.
- Dependencies/integration: depends on UAPI SDEI definitions, GHES, optional `asm/sdei.h`, and `CONFIG_ARM_SDE_INTERFACE`; arch code and firmware event glue use the same event object.
- Risks/study notes: callbacks run in NMI context according to comments, so consumers must be extremely constrained. `sdei_event_unregister()` may return `EINPROGRESS` and must be retried.
