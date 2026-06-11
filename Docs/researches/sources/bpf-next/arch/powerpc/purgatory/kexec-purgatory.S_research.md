# Research: sources/bpf-next/arch/powerpc/purgatory/kexec-purgatory.S

Source group: `group-000852-435eea665e64`
Grouped report: `Docs/researches/groups/group-000852-435eea665e64_research.md`

## `sources/bpf-next/arch/powerpc/purgatory/kexec-purgatory.S`
Exports the raw purgatory blob by `incbin`-ing `arch/powerpc/purgatory/purgatory.ro` into `.rodata` and publishing `kexec_purgatory` plus `kexec_purgatory_size`. This file is a thin binary-link wrapper, so path correctness and blob generation order are the main integration concerns.
