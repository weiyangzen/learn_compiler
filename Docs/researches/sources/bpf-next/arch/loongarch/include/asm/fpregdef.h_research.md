# Research: sources/bpf-next/arch/loongarch/include/asm/fpregdef.h

Source group: `group-000747-afc08743298a`
Grouped report: `Docs/researches/groups/group-000747-afc08743298a_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/fpregdef.h`
Assembler register aliases for floating-point code. It maps ABI names (`fa*`, `ft*`, `fs*`) to `$f*` registers and works around binutils limitations by aliasing `fcsr*` to GPR names when `CONFIG_AS_HAS_FCSR_CLASS` is absent. Integration is all assembly FPU code; the important risk is assembler-version sensitivity.
