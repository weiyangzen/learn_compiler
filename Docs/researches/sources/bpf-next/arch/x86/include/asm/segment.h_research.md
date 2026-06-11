# Research: sources/bpf-next/arch/x86/include/asm/segment.h

Source group: `group-000917-9fcdd6575a3e`
Grouped report: `Docs/researches/groups/group-000917-9fcdd6575a3e_research.md`

## `sources/bpf-next/arch/x86/include/asm/segment.h`
- Central x86 segmentation/GDT/IDT constants and helpers. Defines GDT layouts for 32- vs 64-bit, selector values, CPUNODE encoding, early IDT handler sizing, and load/save helpers for segment registers.
- Deeply integrated with boot, entry, vdso, TLS, Xen PV, and exception handling. Risks: many constants are ABI/hardware-defined, `alternative_io()` changes cpunode read behavior (`lsl` vs `rdpid`), and segment-load helpers rely on exception-table fixups for fault tolerance.
