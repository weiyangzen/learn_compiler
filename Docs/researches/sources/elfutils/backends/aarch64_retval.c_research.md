# Research: sources/elfutils/backends/aarch64_retval.c

Source group: `group-004703-6a4cfd518993`
Grouped report: `Docs/researches/groups/group-004703-6a4cfd518993_research.md`

## `sources/elfutils/backends/aarch64_retval.c`
Purpose: computes DWARF location expressions for AArch64 function return values. It implements HFA detection (`hfa_type`, `member_is_fp`), scalar/aggregate classification, and chooses between GPR, SIMD/HFA, or by-reference return conventions.

Dependencies: libdw DIE inspection APIs, DWARF ops, and AArch64 ABI rules. Integration role: used by tooling that wants ABI-accurate return-value locations from function type DIEs.

Risks/study notes: this is dense ABI logic with recursive type analysis across arrays/structs/unions. There is a likely precedence bug in `if ((i = dwarf_child (ftypedie, &member) != 0))`, which assigns a boolean result rather than the actual return code.
