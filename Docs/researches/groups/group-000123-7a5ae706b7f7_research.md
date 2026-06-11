## `sources/binutils-gdb/bfd/elf64-hppa.c`
Purpose: BFD backend for 64-bit HPPA ELF, covering object-file recognition, link-time section/symbol bookkeeping, dynamic linking artifacts (`.dlt`, `.plt`, `.opd`, `.stub`, `.rela.*`), final relocation application, HP/HP-UX specific program-header shaping, and core-file note/program-header handling. It instantiates two target variants at the bottom: HP-UX `elf64-hppa` and Linux `elf64-hppa-linux`.

Important symbols/configuration:
- Constants encode ABI layout assumptions: `PLT_ENTRY_SIZE=0x10`, `DLT_ENTRY_SIZE=0x8`, `OPD_ENTRY_SIZE=0x10` (half-overlapped function descriptor allocation), and HP-UX interpreter path `"/usr/lib/pa20_64/dld.sl"`.
- `plt_stub[]` is the raw external-call stub template; later code patches DP-relative displacements into its two `ldd` instructions.
- `struct elf64_hppa_link_hash_entry` extends `elf_link_hash_entry` with per-symbol linker-section offsets (`dlt_offset`, `plt_offset`, `opd_offset`, `stub_offset`), saved symbol values for dynsym munging, deferred dynamic relocation chains, and `want_*` flags.
- `struct elf64_hppa_link_hash_table` extends the ELF link hash table with section handles, `gp_offset`, one shared stub section, text/data segment base tracking, synthetic `__text_seg`/`__data_seg` dynsyms, and per-BFD section-symbol caches.
- Backend macros wire this file into generic ELF/BFD hooks: object probing, dynamic section creation, relocation scanning, relocation execution, late sizing, dynamic symbol/section finalization, PHDR shaping, core-note parsing, and target descriptors via two `#include "elf64-target.h"` instantiations.

Dependencies:
- Heavy reliance on generic BFD/ELF infrastructure from `elf-bfd.h`, `libbfd.h`, `elf-hppa.h`, `libhppa.h`, and `elf/hppa.h`.
- Uses HPPA helper tables/functions not defined here, especially `elf_hppa_howto_table`, `hppa_field_adjust`, `re_assemble_*`, `elf_hppa_sort_unwind`, and generic ELF link helpers like `_bfd_elf_final_link`, `bfd_elf_link_record_dynamic_symbol`, `_bfd_get_gp_value`.
- Depends on relocation enum values and HP-specific section/program-header constants from the HPPA ELF headers.

Integration role:
- `elf64_hppa_object_p` validates OSABI differently for Linux vs HP-UX targets, then maps ELF flags to BFD arch/mach.
- `elf64_hppa_check_relocs` is the main pre-link scanner: classifies relocation needs into DLT/PLT/STUB/OPD/dynamic-reloc buckets, allocates/creates linker sections on demand, records local/global reference counts, and caches section-symbol indices for PIC links.
- `elf64_hppa_late_size_sections` converts recorded wants/refcounts into concrete section sizes and offsets, synthesizes `__text_seg`/`__data_seg`, allocates buffers for linker-created sections, and populates dynamic table tags.
- `elf64_hppa_finish_dynamic_symbol`, `elf64_hppa_finalize_opd`, `elf64_hppa_finalize_dlt`, and `elf64_hppa_finalize_dynreloc` materialize actual contents and relocation entries after layout is known.
- `elf_hppa_final_link_relocate` and `elf64_hppa_relocate_section` implement final relocation semantics, including call redirection via stubs, DLT/OPD creation for locals, GP-relative calculations, SEGREL handling, and emission of local dynamic relocs when linking PIC/shared outputs.
- HP-UX-specific integration includes forced `PT_PHDR` creation for DSOs, `PF_HP_CODE` marking on PT_LOADs, and nonstandard core-file support.

Risks:
- Several comments admit incomplete or approximate behavior: only one global stub section, unresolved semantics for some TP relocations, and a leaked `section_syms` array.
- Many paths encode ABI quirks via handwritten offsets and synthetic symbols; mistakes here would silently corrupt PLT/OPD/DLT contents or emitted relocation addends.
- Local-symbol relocation handling uses low-bit tagging in offset arrays to mark initialization; this is compact but fragile.
- Some safety checks are runtime-only (`BFD_ASSERT`, branch range checks, stub DP-range checks), so malformed or edge-case inputs may fail late.
- Logic depends on HP dynamic-linker oddities, including DT entries, placeholder scratchpad assumptions, and suppression/restoration of unresolved shared-library symbol warnings.

Study notes:
- The backend treats HPPA “DLT” as GOT, and `.opd` as canonical function descriptor storage; understanding those two abstractions is key.
- Dynamic function symbols may intentionally have different values in `.dynsym` vs normal `.symtab`; `st_value/st_shndx` save-and-restore is central.
- There are three parallel flows to track: pre-scan (`check_relocs`), sizing/allocation (`late_size_sections`), and final emission (`finish_*` plus `relocate_section`).
- The bottom macro block is effectively the backend registration table; compare HP-UX vs Linux overrides there to see target-policy differences.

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
