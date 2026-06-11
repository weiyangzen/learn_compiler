# Research: sources/bpf-next/arch/x86/boot/startup/sme.c

Source group: `group-000901-0bb49b419a31`
Grouped report: `Docs/researches/groups/group-000901-0bb49b419a31_research.md`

## `sources/bpf-next/arch/x86/boot/startup/sme.c`
Implements SME/SEV/SNP memory-encryption enablement and in-place kernel/initrd encryption, including workarea/page-table construction, encrypted/decrypted dual mappings, page-size-aware mapping population, and final `sme_enable()` capability probing. This is one of the most delicate files in the set because it combines CPUID/MSR policy, CC blob/SNP consistency checks, physical-mask changes, and self-relocating encryption mechanics in an identity-mapped early-boot environment.
