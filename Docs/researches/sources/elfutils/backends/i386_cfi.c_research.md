# Research: sources/elfutils/backends/i386_cfi.c

Source group: `group-004703-6a4cfd518993`
Grouped report: `Docs/researches/groups/group-004703-6a4cfd518993_research.md`

## `sources/elfutils/backends/i386_cfi.c`
Purpose: supplies ABI-default DWARF CFI for i386. It marks call-saved GPRs and segment registers as same-value, defines CFA from `%esp`, and sets `%eip` as the return-address register.

Dependencies: DWARF CFA opcodes and x86 DWARF register numbering. Integration role: fallback unwind metadata for i386 code.

Risks/study notes: segment registers are treated as call-saved “if ever used,” which is subtle ABI behavior. `data_alignment_factor = 4` matches upward offsets from CFA in this model.
