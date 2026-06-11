# Research: sources/bpf-next/arch/s390/kernel/alternative.c

Source group: `group-000867-903049a48928`
Grouped report: `Docs/researches/groups/group-000867-903049a48928_research.md`

## `sources/bpf-next/arch/s390/kernel/alternative.c`
- Runtime alternative-patching engine for s390: scans `struct alt_instr` ranges and overwrites original instructions when facility bits, machine-feature bits, or speculation-mitigation state match.
- Key symbols are `machine_features`, `alt_debug`, `__apply_alternatives()`, and `alternative_dump()`; dependencies include facility tests, machine-feature tests, nospec state, and `s390_kernel_write()`. This is early-boot/code-patching infrastructure, so ordering and instruction-length correctness are the primary risks.
