# Research: sources/bpf-next/arch/powerpc/Makefile

Source group: `group-000808-0e8bc6874e65`
Grouped report: `Docs/researches/groups/group-000808-0e8bc6874e65_research.md`

## `sources/bpf-next/arch/powerpc/Makefile`
Main PowerPC build rules and toolchain flag orchestration. It auto-detects cross prefixes, selects default defconfigs, sets ABI/endianness/BITS flags, configures module linker behavior, applies numerous compiler feature flags (`-mabi`, `-mcmodel`, `-mprefixed`, `-mpcrel`, no altivec/vsx/mma/spe, no unwind tables), defines boot image targets, generated defconfigs, `vdso_prepare`, stack protector setup, and a binutils 2.37 guard.

Dependencies are Kconfig symbols, toolchain feature tests, and many subordinate boot/vdso scripts. Integration role: this is the architecture’s central build policy file, directly shaping emitted PPC code and supported targets. Risks/study points: many flags are ABI-sensitive; module/percpu relocation comments explain why `-mcmodel=large` is forced in some cases; generated boot-image targets are extensive and firmware-specific.
