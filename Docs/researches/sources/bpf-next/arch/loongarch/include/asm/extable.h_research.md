# Research: sources/bpf-next/arch/loongarch/include/asm/extable.h

Source group: `group-000747-afc08743298a`
Grouped report: `Docs/researches/groups/group-000747-afc08743298a_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/extable.h`
Defines the LoongArch exception-table entry format and fixup helpers. Entries use relative offsets plus `type/data`, `ARCH_HAS_RELATIVE_EXTABLE` is advertised, and `ex_handler_bpf()` is conditionally available under `CONFIG_BPF_JIT`. Integration is fault fixup for copy/user access and JITed code; study note is that fixup swapping must preserve relative offsets correctly.
