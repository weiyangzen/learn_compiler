# Research: sources/bpf-next/arch/arc/include/asm/disasm.h

Source group: `group-000681-c75cdfa34ecb`
Grouped report: `Docs/researches/groups/group-000681-c75cdfa34ecb_research.md`

## `sources/bpf-next/arch/arc/include/asm/disasm.h`
Instruction-decoding support for unaligned access emulation, kprobes, and kgdb. It defines opcode enums, flow classification, field extraction macros, `struct disasm_state`, and helper declarations to decode/register-read-register-write. Risk: `FIELD_u6(word)` references `FIELDC(word)`, which does not appear defined here and looks like a real typo; several sign-extension macros for long branches also merit careful checking.
