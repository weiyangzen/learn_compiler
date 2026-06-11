# Research: sources/bpf-next/arch/powerpc/include/asm/cputable.h

Source group: `group-000811-272027942795`
Grouped report: `Docs/researches/groups/group-000811-272027942795_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/cputable.h`
Purpose: central CPU feature/model description for powerpc. It defines `struct cpu_spec`, feature bit namespaces, common feature-set aggregates, and discovery/fixup interfaces.
Key symbols/config: `struct cpu_spec`, `cpu_setup_t`, `cpu_restore_t`, `CPU_FTR_*`, `CPU_FTRS_*`, `CPU_FTRS_POSSIBLE`, `CPU_FTRS_ALWAYS`, `identify_cpu()`, `do_feature_fixups()`, `cur_cpu_spec`.
Integration/risk/study: This is foundational arch metadata used by boot, feature probing, ELF hwcaps, atomics, cache, and exception code. The layered feature macros are dense and configuration-dependent; studying the `POSSIBLE` vs `ALWAYS` computation is especially important.
