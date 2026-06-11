# Research: sources/bpf-next/arch/xtensa/lib/strnlen_user.S

Source group: `group-000958-5d0667b87d22`
Grouped report: `Docs/researches/groups/group-000958-5d0667b87d22_research.md`

## `sources/bpf-next/arch/xtensa/lib/strnlen_user.S`
- Purpose: `__strnlen_user` returning length including NUL terminator, or zero on fault.
- Key symbols/config: aligned 32-bit scanning with byte masks, plus odd/halfword-aligned entry handling. `.fixup` returns `0` on access error.
- Dependencies/integration: user string probing primitive for syscall argument handling and copy checks.
- Risks/study notes: the “include terminating zero” contract differs from plain `strlen`. The pointer math uses an overincrement trick (`a4 = a2 - 4`) that is easy to misread.
