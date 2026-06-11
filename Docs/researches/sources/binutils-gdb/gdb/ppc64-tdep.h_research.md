# Research: sources/binutils-gdb/gdb/ppc64-tdep.h

Source group: `group-000337-ad0454975c37`
Grouped report: `Docs/researches/groups/group-000337-ad0454975c37_research.md`

## `sources/binutils-gdb/gdb/ppc64-tdep.h`
- Purpose: small declaration surface for PPC64-specific helpers.
- Important symbols/config:
  - `ppc64_skip_trampoline_code`
  - `ppc64_convert_from_func_ptr_addr`
  - `ppc64_elf_make_msymbol_special`
- Dependencies: `gdbarch`, `frame_info_ptr`, `target_ops`, ELF/BFD symbol types.
- Integration role: lets Linux/PPC64 and generic PPC code call into shared 64-bit trampoline and descriptor logic.
- Risks/study notes: this header is intentionally narrow; most PPC64 complexity lives in the `.c` pattern tables and target-resolution helpers.
