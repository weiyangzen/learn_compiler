# Research: sources/bpf-next/arch/mips/lib/strnlen_user.S

Source group: `group-000791-96cb93fed864`
Grouped report: `Docs/researches/groups/group-000791-96cb93fed864_research.md`

## `sources/bpf-next/arch/mips/lib/strnlen_user.S`
Purpose: assembly backend to measure user string length up to a limit, including terminating NUL.

Important symbols/configuration: `__strnlen_user_asm`; returns size including NUL, or `0` on fault.

Dependencies/integration: uses exception-table loads and optional EVA access.

Risks: comment explicitly accepts a small overread risk into early KSEG0 for performance.

Study notes: unlike `strncpy_user`, this returns `0` on fault rather than `-EFAULT`.
