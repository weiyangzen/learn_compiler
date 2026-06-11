# Research: sources/binutils-gdb/gas/testsuite/gas/i386/hle.s

Source group: `group-000237-b924295a2fc2`
Grouped report: `Docs/researches/groups/group-000237-b924295a2fc2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/hle.s`
- Purpose: exhaustive syntax coverage for Hardware Lock Elision prefixes `xacquire` and `xrelease` on many lockable instructions, in both AT&T and Intel syntax.
- Important symbols/config: `_start`; repeated prefix-order variants (`xacquire lock`, `lock xacquire`), explicit raw-prefix equivalents via `.byte 0xf0/.byte 0xf2/.byte 0xf3`, and many instruction classes: arithmetic, bit test, `cmpxchg`, `xadd`, `xchg`, inc/dec/not/neg, `cmpxchg8b`.
- Dependencies/integration: heavy exercise of prefix parsing/canonicalization, instruction admissibility under lock/HLE, memory-operand checks, and syntax parity.
- Risks/study notes: one of the highest combinatorial files here. It is valuable because HLE bugs often arise from prefix ordering and instruction eligibility rather than operand encoding itself.
