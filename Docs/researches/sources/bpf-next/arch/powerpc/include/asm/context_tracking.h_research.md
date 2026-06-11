# Research: sources/bpf-next/arch/powerpc/include/asm/context_tracking.h

Source group: `group-000811-272027942795`
Grouped report: `Docs/researches/groups/group-000811-272027942795_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/context_tracking.h`
Purpose: small assembly-facing macro choosing `schedule_user` vs `schedule` when context tracking is enabled. Used in low-level code that needs a branch mnemonic.
Key symbols/config: `CONFIG_CONTEXT_TRACKING_USER`, `SCHEDULE_USER`.
Integration/risk/study: Tiny but integration-relevant for exception/return paths.
