# Research: sources/bpf-next/arch/sh/include/asm/vmlinux.lds.h

Source group: `group-000878-7d2721c32216`
Grouped report: `Docs/researches/groups/group-000878-7d2721c32216_research.md`

## `sources/bpf-next/arch/sh/include/asm/vmlinux.lds.h`
- Purpose/key symbols: SH linker-script extension adding `DWARF_EH_FRAME` section emission and `__start/__stop_eh_frame` symbols when DWARF unwinding is enabled.
- Dependencies/integration/risks: Integrates directly with final kernel linker script and unwinder section discovery. Risk is linker-layout sensitivity.
