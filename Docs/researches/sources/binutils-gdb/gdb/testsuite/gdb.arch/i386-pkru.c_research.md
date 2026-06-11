# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/i386-pkru.c

Source group: `group-000370-e499b4997828`
Grouped report: `Docs/researches/groups/group-000370-e499b4997828_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/i386-pkru.c`
Purpose: test program for Intel protection-keys register access and GDB register visibility. Important pieces are inline `rdpkru`, `wrpkru`, `have_pkru` using `x86-cpuid.h`, and two `nop` breakpoint markers around write/readback. Dependencies are CPUID helpers and CPU support for `PKU`; integration role is architecture register testing. Risk/study note: the file avoids assembler mnemonics by emitting opcode bytes directly, and behavior is gated by runtime feature detection.
