# Research: sources/binutils-gdb/gas/testsuite/gas/hppa/basic/sub.s

Source group: `group-000227-91958c1a3e43`
Grouped report: `Docs/researches/groups/group-000227-91958c1a3e43_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/hppa/basic/sub.s`
- Purpose: PA-RISC 1.1 assembler coverage for register-register subtract-family instructions and condition completers.
- Important symbols/configuration: `.level 1.1`, `.code`, `.align 4`; exercises `sub`, `subo`, `subb`, `subbo`, `subt`, `subto` plus completers like `= < <= << <<= sv od tr <> >= > >>= >> nsv ev`, and option orderings with `tsv`, `b`, `tc`.
- Dependencies/integration: Input for the HPPA GAS opcode parser/encoder; relies on backend handling of completer permutations, including reordered forms such as `sub,tsv,b,...`.
- Risks/study notes: No corner-value registers/immediates are used; the value is in syntax coverage and completer normalization, especially multiple-completer order handling.
