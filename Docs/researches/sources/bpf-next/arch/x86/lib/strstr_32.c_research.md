# Research: sources/bpf-next/arch/x86/lib/strstr_32.c

Source group: `group-000947-f72227e40573`
Grouped report: `Docs/researches/groups/group-000947-f72227e40573_research.md`

## `sources/bpf-next/arch/x86/lib/strstr_32.c`
- Purpose: 32-bit assembly implementation of `strstr`.
- Important symbols: Single exported `strstr()` using `repne scasb` to find needle length and `repe cmpsb` to scan the haystack.
- Dependencies/integration: Depends on x86 register conventions and is exported as the arch implementation.
- Risks/study notes: Empty-needle handling is encoded implicitly through flags after `decl %ecx`; the comment calls that out. The code is compact but brittle, so stepping through register state is the main study path.
