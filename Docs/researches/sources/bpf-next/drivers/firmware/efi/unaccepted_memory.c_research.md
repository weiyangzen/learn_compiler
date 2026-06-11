# Research: sources/bpf-next/drivers/firmware/efi/unaccepted_memory.c

Source group: `group-001297-659215880a9a`
Grouped report: `Docs/researches/groups/group-001297-659215880a9a_research.md`

## `sources/bpf-next/drivers/firmware/efi/unaccepted_memory.c`
Purpose: manage EFI “unaccepted memory” using a bitmap and architecture-specific acceptance calls. Key symbols are `accept_memory()`, `range_contains_unaccepted_memory()`, `accepting_list`, and the `unaccepted_memory_lock`. Dependencies: EFI unaccepted-memory table access, bitmap iteration helpers, `arch_accept_memory()`, and optional vmcore callback registration. Integration role: central runtime service for on-demand acceptance and crashdump filtering of not-yet-accepted pages. Risks/study notes: concurrency is carefully managed with an accepting-range list to avoid duplicate acceptance; comments explain extra guard-page acceptance to avoid fatal speculative/unaligned accesses into unaccepted memory.
