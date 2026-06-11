# Research: sources/binutils-gdb/gas/config/obj-elf.h

Source group: `group-000173-8cda1cea4886`
Grouped report: `Docs/researches/groups/group-000173-8cda1cea4886_research.md`

## `sources/binutils-gdb/gas/config/obj-elf.h`
- Purpose: ELF backend configuration header exposing object-format hooks, per-symbol extra state, ELF section-match metadata, and helper macros for generic GAS code.
- Important symbols/configuration: `OBJ_ELF`, `struct elf_obj_sy`, `struct elf_section_match`, `S_GET_SIZE/S_SET_SIZE`, `S_GET_ALIGN/S_SET_ALIGN`, `S_GET_OTHER/S_SET_OTHER`, hook macros for begin/end/app-file/frob-symbol/adjust-symtab, stab-section policy, ECOFF-debug compatibility hooks.
- Dependencies: includes `bfd/elf-bfd.h`, `targ-cpu.h`, `obj-elf-attr.h`; conditionally references ECOFF types and target debug flags.
- Integration role: the compile-time contract for ELF builds, letting generic GAS invoke ELF-specific symbol copying, section safety rules, common parsing, group naming, and optional ECOFF interop.
- Risks/study notes: `struct elf_obj_sy` stores deferred `.size` expressions and versioning metadata that are resolved late in `elf_frob_symbol`/`elf_frob_file_before_adjust`. The header also conditionally rewires stab handling when `ECOFF_DEBUGGING` is active, so debugging behavior is target/mode dependent even under ELF.
