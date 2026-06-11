# Research: sources/bpf-next/arch/arm64/include/asm/current.h

Source group: `group-000727-8a5d3c44d6c5`
Grouped report: `Docs/researches/groups/group-000727-8a5d3c44d6c5_research.md`

## `sources/bpf-next/arch/arm64/include/asm/current.h`
Purpose: obtain `current` from `sp_el0`. Key symbols: `get_current()`, macro `current`. Depends on the arm64 convention that `sp_el0` holds the current task pointer in kernel context; integrates everywhere `current` is used. Risks/study: the helper intentionally uses raw `mrs` rather than `read_sysreg()` so the compiler can cache the value.
