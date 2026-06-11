# Research: sources/bpf-next/arch/arc/include/asm/kgdb.h

Source group: `group-000681-c75cdfa34ecb`
Grouped report: `Docs/researches/groups/group-000681-c75cdfa34ecb_research.md`

## `sources/bpf-next/arch/arc/include/asm/kgdb.h`
ARC kgdb ABI glue. It sets register counts, breakpoint instruction size/opcode mechanism (`trap_s 0x4`), and GDB register numbering for ARC registers. Dependencies include `ptrace.h` layouts and `CONFIG_KGDB`. Risk: register numbering is explicitly tied to GDB 7.5 and not older GDBs.
