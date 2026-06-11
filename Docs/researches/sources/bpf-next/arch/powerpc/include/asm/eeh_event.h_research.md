# Research: sources/bpf-next/arch/powerpc/include/asm/eeh_event.h

Source group: `group-000811-272027942795`
Grouped report: `Docs/researches/groups/group-000811-272027942795_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/eeh_event.h`
Purpose: EEH event queue item definition and event-handling API. It separates PE failure notification from later recovery processing.
Key symbols/config: `struct eeh_event`, `eeh_event_init()`, `eeh_send_failure_event()`, `eeh_remove_event()`, `eeh_handle_normal_event()`, `eeh_handle_special_event()`.
Integration/risk/study: Small coordination layer tied directly to `eeh.h` PE objects.
