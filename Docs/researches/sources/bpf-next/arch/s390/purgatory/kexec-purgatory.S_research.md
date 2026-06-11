# Research: sources/bpf-next/arch/s390/purgatory/kexec-purgatory.S

Source group: `group-000875-0e8166ea89a0`
Grouped report: `Docs/researches/groups/group-000875-0e8166ea89a0_research.md`

## `sources/bpf-next/arch/s390/purgatory/kexec-purgatory.S`
Embeds the generated `purgatory.ro` blob into the kernel image. It defines `kexec_purgatory`/`kexec_purgatory_end` via `.incbin` and exports `kexec_purgatory_size`; dependency is the build artifact from the purgatory Makefile. Integration role is binary packaging for the kexec loader path.
