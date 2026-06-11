# Research: sources/binutils-gdb/gdb/ppc64-tdep.c

Source group: `group-000337-ad0454975c37`
Grouped report: `Docs/researches/groups/group-000337-ad0454975c37_research.md`

## `sources/binutils-gdb/gdb/ppc64-tdep.c`
- Purpose: common PPC64 support focused on PLT/trampoline decoding, ELFv1 function descriptors, and minimal-symbol adjustments.
- Important symbols/config:
  - Instruction-construction macros (`insn_d`, `insn_ds`, `insn_xfx`, `prefix`, etc.) encode matcher constants for PPC64 linkage stubs.
  - Twelve `ppc64_standard_linkage*` pattern tables cover multiple ELFv1/ELFv2 and Power10 PC-relative PLT stub variants.
  - `ppc64_skip_trampoline_code_1` / `ppc64_skip_trampoline_code`: detect a PLT stub, compute the target entry, optionally resolve through solib trampolines, and on ELFv2 skip local/global entrypoint prefixes.
  - `ppc64_convert_from_func_ptr_addr`: converts `.opd` function descriptors into real code addresses by reading section contents and adjusting for relocation bases.
  - `ppc64_elf_make_msymbol_special`: for synthetic dot symbols, copies size from the backing ELF symbol.
- Dependencies: PPC instruction helpers from `ppc-tdep.h`, frame/reg access, ELF/BFD APIs, `find_solib_trampoline_target`, entrypoint skip hook.
- Integration role: shared PPC64 glue used by Linux/PPC64 ABI setup and function-pointer handling.
- Risks:
  - PLT recognition is pattern-driven and highly version/assembler/linker specific.
  - Reverse execution relies on ABI-specific saved-`r2` stack slots (`40` for ELFv1, `24` for ELFv2).
  - `.opd` conversion assumes section-wide relocation behavior and target sections being present.
- Study notes: the main mental model is “match stub shape -> compute PLT offset -> read descriptor/entry -> optionally skip ELFv2 local-entry prefix”.
