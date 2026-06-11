# Research: sources/bpf-next/arch/arm/mm/pabort-legacy.S

Source group: `group-000715-aacd6da60bad`
Grouped report: `Docs/researches/groups/group-000715-aacd6da60bad_research.md`

## `sources/bpf-next/arch/arm/mm/pabort-legacy.S`
- Purpose: Legacy prefetch-abort shim that forwards abort context to common C handling.
- Key symbols/config: `legacy_pabort` moves aborted PC from `r4` into `r0`, loads a hardcoded fault status `#5` into `r1`, and branches to `do_PrefetchAbort`.
- Dependencies/integration: Used by older processor descriptors in the various `proc-*.S` files through `define_processor_functions(... pabort=legacy_pabort ...)`.
- Risks/study notes: No hardware fault register read here; all decoding relies on the fixed status value and common handler behavior.
