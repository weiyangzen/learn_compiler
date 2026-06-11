# Research: sources/bpf-next/arch/loongarch/include/asm/asm.h

Source group: `group-000747-afc08743298a`
Grouped report: `Docs/researches/groups/group-000747-afc08743298a_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/asm.h`
Assembler portability layer for LoongArch low-level code. It defines width-sensitive opcode aliases (`REG_*`, `INT_*`, `LONG_*`, `PTR_*`), optional prefetch wrappers (`PREF`, `PREFX`), stack alignment, and `_ASM_NOKPROBE` section emission gated by `CONFIG_CPU_HAS_PREFETCH`, `CONFIG_KPROBES`, and 32/64-bit size macros. This is a foundational include for `.S` code; the main risk is silent misassembly if type-size/config assumptions diverge from the actual ABI.
