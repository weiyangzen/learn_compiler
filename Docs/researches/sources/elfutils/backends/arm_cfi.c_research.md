# Research: sources/elfutils/backends/arm_cfi.c

Source group: `group-004703-6a4cfd518993`
Grouped report: `Docs/researches/groups/group-004703-6a4cfd518993_research.md`

## `sources/elfutils/backends/arm_cfi.c`
Purpose: emits ABI-default DWARF CFI for ARM. It sets CFA from SP, restores SP from CFA, preserves callee-saved GPRs and VFP callee-saved regs, and aliases PC to LR by default.

Dependencies: DWARF CFA ops and ARM DWARF register numbering. Integration role: fallback unwind defaults for ARM code.

Risks/study notes: `data_alignment_factor = 4` is notable because many other backends use negative stack growth factors. The two-byte ULEB encoding macro for VFP reg numbers is a local encoding detail worth understanding before edits.
