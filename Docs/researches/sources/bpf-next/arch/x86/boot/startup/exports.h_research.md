# Research: sources/bpf-next/arch/x86/boot/startup/exports.h

Source group: `group-000901-0bb49b419a31`
Grouped report: `Docs/researches/groups/group-000901-0bb49b419a31_research.md`

## `sources/bpf-next/arch/x86/boot/startup/exports.h`
Linker-style export aliases mapping selected startup symbols from `__pi_*` names to public names like `early_set_pages_state`, `sev_es_terminate`, and `snp_cpuid`. Its purpose is to selectively pierce the startup-code namespace confinement established in the Makefile.
