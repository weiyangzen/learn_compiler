# Research: sources/binutils-gdb/gdb/features/i386/32bit-linux.c

Source group: `group-000303-99bca8a43683`
Grouped report: `Docs/researches/groups/group-000303-99bca8a43683_research.md`

## `sources/binutils-gdb/gdb/features/i386/32bit-linux.c`
Purpose: generated builder for Linux-specific 32-bit x86 additions. Important symbols/config: vector `i386_tls_gdt_reg`, `orig_eax` at regnum 41, system regs `i386_tls_gdt_0..2`. Dependencies/integration: supplements the i386 core feature with syscall restart state and TLS GDT entries. Risks/study: explicit regnum 41 ties this to Linux ptrace/register ABI ordering.
