# Research: sources/binutils-gdb/bfd/coff-x86_64.c

Source group: `group-000091-d5e6fa957af8`
Grouped report: `Docs/researches/groups/group-000091-d5e6fa957af8_research.md`

## `sources/binutils-gdb/bfd/coff-x86_64.c`
- Purpose: BFD backend for AMD64 COFF, serving both generic COFF and PE/PE+ style configurations via compile-time feature macros.
- Important symbols/configuration: `coff_amd64_reloc` is the central relocation-adjustment hook, handling common-symbol quirks, relocatable output, PC-relative bias, `IMAGEBASE`, and variable-size writes; `howto_table[]` defines PE names (`IMAGE_REL_AMD64_*`) plus GNU-extended ELF-style names (`R_X86_64_*`); `CALC_ADDEND` is a nontrivial macro that reconstructs original addends from COFF symbol state; `coff_amd64_rtype_to_howto` adjusts addends further for PE rules, `SECREL`, and special `REL32_n` forms.
- Dependencies: Pulls constants from `coff/x86_64.h`, generic COFF infrastructure from `libcoff.h`/`coffcode.h`, and PE-specific helpers through conditional `COFF_WITH_PE` / `COFF_WITH_pex64` code paths.
- Integration role: Supplies the relocation model, target descriptor(s), and PE-specific section relocation pass (`coff_pe_amd64_relocate_section`) needed for AMD64 object reading/linking. Optional bigobj support exports a second `bfd_target`.
- Risks: This is heavily macro- and mode-dependent; behavior changes materially between plain COFF and PE builds. Addend handling is intentionally “hackish” in comments and easy to regress, especially for common symbols, weak symbols, `IMAGEBASE`, and section-relative relocs. PE `R_SECTION` rewriting mutates reloc types in place before generic relocation runs.
- Study notes: Read in layers: `howto_table[]`, `coff_amd64_reloc`, `CALC_ADDEND`, then `coff_amd64_rtype_to_howto`. The target vector is straightforward compared with the relocation logic.
