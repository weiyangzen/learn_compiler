# Research: sources/bpf-next/arch/powerpc/kernel/audit_32.h

Source group: `group-000818-68641e91671a`
Grouped report: `Docs/researches/groups/group-000818-68641e91671a_research.md`

## `sources/bpf-next/arch/powerpc/kernel/audit_32.h`
- Purpose: minimal declaration header for 32-bit PowerPC syscall audit classification.
- Important symbols: `ppc32_classify_syscall(unsigned)`.
- Dependencies: none beyond inclusion guards; implementation is elsewhere.
- Integration role: exposes the audit classifier to code that needs PowerPC 32-bit syscall categorization without pulling a larger interface.
- Risks/study notes: no inline documentation or types beyond `int`; behavior must be inferred from the implementation site, not this header.
