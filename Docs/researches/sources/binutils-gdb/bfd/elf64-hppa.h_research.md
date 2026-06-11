# Research: sources/binutils-gdb/bfd/elf64-hppa.h

Source group: `group-000123-7a5ae706b7f7`
Grouped report: `Docs/researches/groups/group-000123-7a5ae706b7f7_research.md`

## `sources/binutils-gdb/bfd/elf64-hppa.h`
Purpose: Small public/internal header for ELF64 HPPA backend declarations and relocation-family aliases shared with assembler/backend code.

Important symbols/configuration:
- Declares `elf64_hppa_reloc_final_type(...)` and `bfd_elf64_hppa_gen_reloc_type(...)`, which appear to translate or generate HPPA relocation variants.
- Defines generic HPPA relocation aliases:
  - `R_HPPA_NONE -> R_PARISC_NONE`
  - `R_HPPA -> R_PARISC_DIR64`
  - `R_HPPA_GOTOFF -> R_PARISC_DLTREL21L`
  - `R_HPPA_PCREL_CALL -> R_PARISC_PCREL21L`
  - `R_HPPA_ABS_CALL -> R_PARISC_DIR17F`
  - `R_HPPA_COMPLEX -> R_PARISC_UNIMPLEMENTED`
- Header comment says these aliases are intended to be the assembler-visible “basic relocations,” with richer BFD-internal variants hidden behind backend mapping.

Dependencies:
- Includes `elf-bfd.h`, `libhppa.h`, and `elf/hppa.h`; the declarations depend on `elf_hppa_reloc_type`, `bfd`, `asymbol`, and PA-RISC relocation enums/types defined there.

Integration role:
- Acts as the thin interface between generic/assembler-side relocation requests and ELF64 HPPA-specific relocation expansion.
- The alias macros support cross-format sharing between SOM and ELF by naming abstract HPPA relocation intents, then mapping them to ELF64 PARISC relocation numbers here.

Risks:
- The abstraction only works if GAS and backend agree on these “basic” relocations; drift would misclassify relocations early.
- `R_HPPA_COMPLEX` mapping to `R_PARISC_UNIMPLEMENTED` suggests some relocation forms are expected to be lowered later, so direct use without backend mediation would be unsafe.

Study notes:
- This header is intentionally narrow: most behavior lives in `elf64-hppa.c` and shared HPPA helpers.
- Read it as a vocabulary layer: it tells you which relocations are treated as canonical entry points before backend-specific rewriting.
