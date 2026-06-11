# Research: sources/bpf-next/arch/powerpc/purgatory/Makefile

Source group: `group-000852-435eea665e64`
Grouped report: `Docs/researches/groups/group-000852-435eea665e64_research.md`

## `sources/bpf-next/arch/powerpc/purgatory/Makefile`
Builds the relocatable PowerPC kexec purgatory blob (`purgatory.ro`) from `trampoline_$(BITS).o`, then wraps it as `kexec-purgatory.o`. It explicitly strips profile-guided optimization flags because overlapping text sections break kexec’s expectations.
