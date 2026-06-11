# Research: sources/binutils-gdb/gas/config/tc-d10v.h

Source group: `group-000180-4fc1be20d1b3`
Grouped report: `Docs/researches/groups/group-000180-4fc1be20d1b3_research.md`

## `sources/binutils-gdb/gas/config/tc-d10v.h`
- Purpose: target glue for the D10V backend.
- Important symbols/config: `TC_D10V`, big-endian output, `TARGET_ARCH bfd_arch_d10v`, `TARGET_FORMAT "elf32-d10v"`, `MD_PCREL_FROM_SECTION`, `LOCAL_LABELS_FB`, `DIFF_EXPR_OK`, `WORKING_DOT_WORD`.
- Integration role: wires `md_cleanup`, `md_do_align`, `tc_frob_label`, `tc_fix_adjustable`, and `md_flush_pending_output` to D10V-specific helpers so pending packed instructions are flushed around labels/alignment/output boundaries.
- Risks/study notes: behavior depends heavily on `d10v_cleanup`; the header makes cleanup part of several generic assembler hooks, so label/alignment timing matters for correctness.
