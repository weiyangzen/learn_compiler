# Research: sources/bpf-next/arch/powerpc/include/asm/runlatch.h

Source group: `group-000816-01d56537312d`
Grouped report: `Docs/researches/groups/group-000816-01d56537312d_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/runlatch.h`
- PPC64-only interface for toggling the runlatch hardware state, primarily around idle transitions.
- Public surface is `ppc64_runlatch_on()`/`off()` macros wrapping `__ppc64_runlatch_on/off()` with feature checks, thread-local flag checks, and hard IRQ disable/enable sequencing.
- Dependencies are implicit on CPU feature detection, PACA state, thread flags, and hard-IRQ primitives from surrounding PPC headers.
- Risks/study notes: these macros deliberately bypass soft interrupt-disable semantics, so they are only appropriate in narrow low-level contexts; correctness depends on PACA IRQ state bookkeeping (`PACA_IRQ_HARD_DIS`).
