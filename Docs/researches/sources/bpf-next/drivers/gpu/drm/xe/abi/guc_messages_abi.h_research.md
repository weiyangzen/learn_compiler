# Research: sources/bpf-next/drivers/gpu/drm/xe/abi/guc_messages_abi.h

Source group: `group-001830-6dbd9e45c609`
Grouped report: `Docs/researches/groups/group-001830-6dbd9e45c609_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/abi/guc_messages_abi.h`
Defines the generic HXG message model used by both CTB and MMIO transports. Important symbols are header masks for origin/type/aux, type constants (`REQUEST`, `EVENT`, `FAST_REQUEST`, `BUSY`, `RETRY`, `FAILURE`, `RESPONSE_SUCCESS`), and per-kind field macros like `GUC_HXG_REQUEST_MSG_0_ACTION`; it has no extra includes. This is the base ABI all higher-level GuC action headers build on; study the distinction between synchronous request/response and asynchronous fast-request/event because many later files encode semantics only by type choice.
