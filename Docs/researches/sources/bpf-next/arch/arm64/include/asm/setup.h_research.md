# Research: sources/bpf-next/arch/arm64/include/asm/setup.h

Source group: `group-000729-8d3c872ce2cd`
Grouped report: `Docs/researches/groups/group-000729-8d3c872ce2cd_research.md`

## `sources/bpf-next/arch/arm64/include/asm/setup.h`
Purpose: boot/setup declarations and a parser for `rodata=` debug modes. `arch_parse_debug_rodata()` mutates `rodata_enabled`/`rodata_full` for `on`, `off`, and `noalias`; globals `__fdt_pointer` and `boot_args` are shared with head code. Risk: only those three strings are accepted, so callers should not expect generic boolean parsing.
