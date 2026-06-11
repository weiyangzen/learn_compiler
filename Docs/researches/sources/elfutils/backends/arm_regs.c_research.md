# Research: sources/elfutils/backends/arm_regs.c

Source group: `group-004703-6a4cfd518993`
Grouped report: `Docs/researches/groups/group-004703-6a4cfd518993_research.md`

## `sources/elfutils/backends/arm_regs.c`
Purpose: maps ARM DWARF register numbers to symbolic names and metadata for core integer regs, FPA, status, and VFP `d0..d31`. It returns `320` when queried for the register-space upper bound.

Dependencies: string ops, DWARF type encodings, and ARM register numbering. Integration role: readelf/debugger register naming and backend metadata.

Risks/study notes: the function handles both legacy FPA aliases and later VFP numbering, which is easy to misread. `regno 13..15` synthesize `sp`, `lr`, `pc` by indexing short strings rather than explicit cases.
