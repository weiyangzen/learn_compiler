# Research: sources/bpf-next/arch/s390/include/asm/crw.h

Source group: `group-000864-627d92b06490`
Grouped report: `Docs/researches/groups/group-000864-627d92b06490_research.md`

## `sources/bpf-next/arch/s390/include/asm/crw.h`
Purpose/role: defines the channel report word format and handler registration API. Important pieces are `struct crw`, `crw_register_handler()`, `crw_unregister_handler()`, and the `CRW_RSC_*` / `CRW_ERC_*` enums.

Dependencies/integration: used by channel-subsystem error/event processing. Study note: handlers are indexed by reporting source code, with `NR_RSCS` fixed at 16.
