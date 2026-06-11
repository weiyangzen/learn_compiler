# Research: sources/bpf-next/arch/x86/boot/startup/sev-startup.c

Source group: `group-000901-0bb49b419a31`
Grouped report: `Docs/researches/groups/group-000901-0bb49b419a31_research.md`

## `sources/bpf-next/arch/x86/boot/startup/sev-startup.c`
Kernel-startup-side SEV/SNP glue that reuses `sev-shared.c` and provides exported runtime-callable helpers like `early_set_pages_state()`, `early_snp_set_memory_private/shared()`, `snp_init()`, and SVSM setup/remap logic. Its integration role is to continue confidential-computing setup after the decompressor hands off, especially for direct firmware boots and for wiring the boot-time CC blob/SVSM calling area into the running kernel’s early environment.
