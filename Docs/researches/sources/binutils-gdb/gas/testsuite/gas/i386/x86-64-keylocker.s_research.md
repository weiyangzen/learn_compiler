# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-keylocker.s

Source group: `group-000249-2e0093f44707`
Grouped report: `Docs/researches/groups/group-000249-2e0093f44707_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-keylocker.s`
Purpose: positive coverage for Key Locker instructions. Important items: `loadiwkey`, `encodekey128/256`, `aesenc*/aesdec*kl`, and wide-key forms, mirrored in Intel syntax. Integration role: acceptance/encoding for newer crypto opcodes and operand order differences across syntaxes. Risks/study notes: the comment mentions AVX512VBMI2, but the body is clearly Key Locker; rely on code, not comment, here.
