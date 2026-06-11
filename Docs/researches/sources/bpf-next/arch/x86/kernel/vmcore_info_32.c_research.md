# Research: sources/bpf-next/arch/x86/kernel/vmcore_info_32.c

Source group: `group-000933-f331f33ce8d3`
Grouped report: `Docs/researches/groups/group-000933-f331f33ce8d3_research.md`

## `sources/bpf-next/arch/x86/kernel/vmcore_info_32.c`
Purpose: exports 32-bit x86 crash-dump metadata for tools consuming `vmcoreinfo`.

- Important symbols: `arch_crash_save_vmcoreinfo()`, optional `node_data` symbol/length export, optional `X86_PAE` config tag.
- Dependencies: `linux/vmcore_info.h`, `linux/pgtable.h`, and `asm/setup.h`.
- Integration role: architecture hook invoked during crash dump setup to publish layout/config facts needed by dump analysis tools.
- Risks: minimal logic; correctness depends on symbol/config names matching dump-tool expectations.
- Study notes: compare with the richer 64-bit variant to see which architecture properties are considered essential.
