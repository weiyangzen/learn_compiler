# Research: sources/bpf-next/arch/x86/tools/gen-insn-attr-x86.awk

Source group: `group-000954-806edfc4eb51`
Grouped report: `Docs/researches/groups/group-000954-806edfc4eb51_research.md`

## `sources/bpf-next/arch/x86/tools/gen-insn-attr-x86.awk`
Purpose: parses the x86 opcode map text and emits dense instruction-attribute tables for the instruction decoder. Important logic: table state machines for primary/escape/group/AVX/XOP tables, operand-to-flag conversion, prefix variants, emitted `inat_*_tables`. Dependencies: x86-opcode-map textual grammar and `inat` flag macros. Integration role: source generator feeding disassembler/decoder tables used in kernel and tests. Risks/study notes: this script encodes ISA semantics; parse errors are fatal, and prefix-variant handling is subtle.
