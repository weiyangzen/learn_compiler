# Research: sources/bpf-next/arch/arm/vdso/Makefile

Source group: `group-000719-eafda8c6c35e`
Grouped report: `Docs/researches/groups/group-000719-eafda8c6c35e_research.md`

## `sources/bpf-next/arch/arm/vdso/Makefile`
- Builds the ARM 32-bit vDSO shared object, its embedded object wrapper, linker script, and host helper `vdsomunge`.
- Important configuration is `CONFIG_VDSO`, forced `-fPIC`, `-O2` for `vgettimeofday.o` to avoid libgcc, BE8-specific linker flags, and the post-link `vdsomunge` step. Integration risk is ABI/toolchain sensitivity: linker script, symbol versions, and float ABI munging must all line up.
