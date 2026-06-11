# Research: sources/bpf-next/arch/powerpc/include/asm/emulated_ops.h

Source group: `group-000811-272027942795`
Grouped report: `Docs/researches/groups/group-000811-272027942795_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/emulated_ops.h`
Purpose: instrumentation for emulated instruction/alignment fault statistics and warnings. It optionally counts per-op emulation events and feeds perf software events.
Key symbols/config: `struct ppc_emulated_entry`, global `ppc_emulated`, `ppc_warn_emulated`, `PPC_WARN_EMULATED()`, `PPC_WARN_ALIGNMENT()`, `CONFIG_PPC_EMULATED_STATS`.
Integration/risk/study: The counting/warning side is conditional, but perf event emission is always part of the public macros. Useful for studying how instruction emulation is observed, not performed.
