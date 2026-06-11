# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-msr_imm-inval.s

Source group: `group-000249-2e0093f44707`
Grouped report: `Docs/researches/groups/group-000249-2e0093f44707_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-msr_imm-inval.s`
Purpose: negative tests for immediate-MSR instructions. Important items: oversized and negative immediates, wrong operand ordering, and memory where register/immediate is expected. Integration role: operand-range and operand-class validation for `rdmsr`/`wrmsrns` immediate forms. Risks/study notes: this suite cares about immediate width semantics, not just mnemonic existence.
