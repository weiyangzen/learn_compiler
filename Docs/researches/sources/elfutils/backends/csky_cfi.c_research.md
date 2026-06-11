# Research: sources/elfutils/backends/csky_cfi.c

Source group: `group-004703-6a4cfd518993`
Grouped report: `Docs/researches/groups/group-004703-6a4cfd518993_research.md`

## `sources/elfutils/backends/csky_cfi.c`
Purpose: provides ABI-default DWARF CFI for C-SKY. It defines CFA from register 14, restores SP from CFA, marks selected callee-saved regs as same-value, and sets LR/register 15 as the return-address register.

Dependencies: DWARF CFA opcodes and backend hook conventions. Integration role: unwind fallback metadata for C-SKY code.

Risks/study notes: register-number choices are hardcoded and should be cross-checked with `csky_register_info()`. `data_alignment_factor = -4` encodes downward-growing stack semantics.
