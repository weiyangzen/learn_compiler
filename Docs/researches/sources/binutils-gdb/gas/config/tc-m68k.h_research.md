# Research: sources/binutils-gdb/gas/config/tc-m68k.h

Source group: `group-000187-0d209a20bbb3`
Grouped report: `Docs/researches/groups/group-000187-0d209a20bbb3_research.md`

## `sources/binutils-gdb/gas/config/tc-m68k.h`
- **Purpose:** Target header wiring m68k GAS hooks/macros into the generic assembler.
- **Key configuration:** Declares big-endian target defaults, ELF format/arch (`elf32-m68k`, `bfd_arch_m68k`), register prefix policy, listing layout, DWARF defaults, object-attribute support, and broken `.word` overflow checking.
- **Integration hooks:** Redirects generic GAS hooks to m68k implementations for MRI mode changes, conditional pseudo-op detection, label/symbol postprocessing, relaxation table access, relocation adjustability, DWARF register mapping, frame-initial instructions, and ELF final processing.
- **Relocation policy:** `EXTERN_FORCE_RELOC` is target-OS-sensitive: plain `elf` and `uclinux` are treated as embedded/no-shared-lib cases, which directly affects the relaxability checks in `tc-m68k.c`. `DIFF_EXPR_OK` and `MD_APPLY_SYM_VALUE(FIX) 0` also shape fixup behavior.
- **Relaxation coupling:** `md_prepare_relax_scan` contains a target-specific rule preventing impossible byte branches to the next instruction by biasing the relax scan. This must stay in sync with the relax table in `tc-m68k.c`.
- **DWARF/CFI:** Exposes 2-byte minimum instruction length, return-column/data-alignment constants, and special uClinux handling where CFI PC-relative encoding is disabled.
- **Symbol metadata:** `struct m68k_tc_sy` stores source file/line and “text label” status so the backend can warn on odd-aligned text labels.
- **Risks / study notes:** This header is small but semantically dense: many backend behaviors in `tc-m68k.c` depend on these macros being exactly aligned with GAS expectations. Changes to `EXTERN_FORCE_RELOC`, relaxation macros, or DWARF constants affect emitted relocations and unwind info, not just parsing.
