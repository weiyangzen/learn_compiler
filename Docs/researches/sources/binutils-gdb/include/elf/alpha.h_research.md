# Research: sources/binutils-gdb/include/elf/alpha.h

Source group: `group-000479-709279ccb789`
Grouped report: `Docs/researches/groups/group-000479-709279ccb789_research.md`

## `sources/binutils-gdb/include/elf/alpha.h`
- Purpose: Alpha ELF ABI definitions for BFD, covering ELF flags, special section/symbol/dynamic-tag values, register-info struct, and relocation numbers.
- Important symbols/configuration: ELF header flags `EF_ALPHA_32BIT`, `EF_ALPHA_CANRELAX`; section flag/type `SHF_ALPHA_GPREL`, `SHT_ALPHA_DEBUG`, `SHT_ALPHA_REGINFO`; `Elf64_RegInfo`; symbol `st_other` values `STO_ALPHA_NOPV`, `STO_ALPHA_STD_GPLOAD`; `DT_ALPHA_PLTRO`; relocation enum `R_ALPHA_*` including GP-relative, branch, shared-library, and TLS relocations; `LITUSE_ALPHA_*` hint kinds.
- Dependencies: includes `elf/reloc-macros.h`; expects generic ELF macros/types.
- Integration role: shared ABI surface for Alpha object production and consumption, especially linker relaxation, GP handling, and TLS relocation processing.
- Risks: comments note parts are “not actually implemented by BFD”, so header coverage can exceed backend behavior; GP-relative and literal-use relocations encode target-specific calling/data model assumptions that generic ELF logic must not flatten.
- Study notes: Alpha’s distinctive concepts here are GP management and `LITUSE` optimization hints. Those are the first things to map when reading Alpha relocation code.
