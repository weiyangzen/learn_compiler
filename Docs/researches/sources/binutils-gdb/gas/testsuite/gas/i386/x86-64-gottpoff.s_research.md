# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-gottpoff.s

Source group: `group-000248-f0bb10fe5b0e`
Grouped report: `Docs/researches/groups/group-000248-f0bb10fe5b0e_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-gottpoff.s`
Purpose: test `@GOTTPOFF` TLS-related relocations in regular and three-operand `add` forms, including `{nf}` prefixed variants.

Important symbols/configuration: `.text`, `_start`; AT&T and Intel syntax blocks. It covers simple `addq`/`movq` from `foo@GOTTPOFF(%rip)`, extended registers (`r16`, `r20`), three-operand add spellings like `addq %r8, foo@GOTTPOFF(%rip), %r16`, and `{nf}` prefixed forms in both syntaxes.

Dependencies: depends on ELF TLS relocation parsing for `@GOTTPOFF`, GAS support for the newer multi-operand add syntax, and `{nf}` prefix parsing.

Integration role: relocation-plus-instruction-form regression test, likely guarding newer assembler syntax extensions interacting with TLS relocations.

Risks: this file mixes two unusual axes at once: TLS relocations and nontraditional add forms. If it fails, root cause isolation may be poor. The semantics of `{nf}` are not explained in-file.

Study notes: this is the best prompt-visible example of relocation expressions embedded in newer GAS multi-operand syntax, not just classic two-operand x86 forms.
