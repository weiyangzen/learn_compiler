# Research: sources/bpf-next/arch/arm64/include/uapi/asm/signal.h

Source group: `group-000730-1c1cc0b1c6aa`
Grouped report: `Docs/researches/groups/group-000730-1c1cc0b1c6aa_research.md`

## `sources/bpf-next/arch/arm64/include/uapi/asm/signal.h`
Purpose: arm64 signal UAPI additions.

Important symbols/configuration: `SA_RESTORER`, `MINSIGSTKSZ`, `SIGSTKSZ`, then generic signal definitions.

Dependencies/integration: libc and user programs consume these constants.

Risks/study notes: `MINSIGSTKSZ` is tied to expanding signal-frame content, especially scalable vector state.
