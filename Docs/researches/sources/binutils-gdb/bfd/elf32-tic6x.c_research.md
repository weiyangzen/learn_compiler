# Research: sources/binutils-gdb/bfd/elf32-tic6x.c

Source group: `group-000119-bf5db9546ec2`
Grouped report: `Docs/researches/groups/group-000119-bf5db9546ec2_research.md`

## `sources/binutils-gdb/bfd/elf32-tic6x.c`
- Purpose: BFD ELF backend for 32-bit TI C6X, covering relocation decoding, dynamic linking/PLT/GOT/DSBT handling, object attribute merging, section hooks, garbage collection support for unwind sections, and `.c6xabi.exidx` post-processing.
- Important symbols/config:
  - `struct elf32_tic6x_link_hash_table` extends `elf_link_hash_table` with backend params (`dsbt_index`, `dsbt_size`), output BFD, and `.dsbt` section pointer.
  - `struct elf32_tic6x_obj_tdata` stores per-object `use_rela_p`; backend supports both RELA and REL, with dual tables `elf32_tic6x_howto_table` and `elf32_tic6x_howto_table_rel`.
  - Constants drive ABI layout: `ELF_DYNAMIC_INTERPRETER`, `DEFAULT_STACK_SIZE`, `PLT_ENTRY_SIZE`.
  - `_tic6x_elf_section_data` attaches per-section unwind metadata and backlinks between text and `SHT_C6000_UNWIND` sections.
- Dependencies/integration:
  - Built on generic BFD/ELF hooks from `elf-bfd.h`, `libbfd.h`, `elf/tic6x.h`, and emits backend behavior via many `#define elf_backend_*` bindings before repeated inclusion of `elf32-target.h`.
  - Integrates with linker-wide features: dynamic symbol adjustment, GOT/PLT sizing, copy reloc generation, section GC, object attribute merging, stack segment sizing, and final dynamic section filling.
  - Produces three target variants from one implementation: generic TIC6X ELF, Linux ABI, and C6000 ELF ABI, each via redefined target macros and `ELF_OSABI`.
- Relocation handling:
  - `elf32_tic6x_reloc_type_lookup`, `elf32_tic6x_reloc_name_lookup`, `elf32_tic6x_info_to_howto[_rel]` map BFD reloc codes and ELF relocation records into howto entries.
  - `elf32_tic6x_relocate_section` is the core linker relocation pass. It handles PLT redirection, DSBT-relative relocations, GOT materialization, dynamic relocation emission for PIC/DSBT outputs, explicit overflow checks for ABI edge cases, and several special encodings (`PCR_*`, `SBR_*`, `PREL31`, `EHTYPE`).
  - `elf32_tic6x_check_relocs` is the first-pass scanner that counts PLT/GOT/dynamic reloc needs and adds implicit `__c6xabi_DSBT_BASE` references for SB-relative relocations.
- Dynamic linking role:
  - `elf32_tic6x_create_dynamic_sections`, `elf32_tic6x_allocate_dynrelocs`, `elf32_tic6x_late_size_sections`, `elf32_tic6x_finish_dynamic_symbol`, and `elf32_tic6x_finish_dynamic_sections` allocate/fill `.plt`, `.got`, `.got.plt`, `.rela.*`, `.dynbss`, `.dynrelro`, and `.dsbt`.
  - PLT entries are emitted as literal instruction sequences with DSBT/GOT-relative addressing; `.dynamic` receives TI-specific tags `DT_C6000_DSBT_BASE/SIZE/INDEX`.
- Unwind and ABI handling:
  - `elf32_tic6x_gc_mark_extra_sections`, `elf32_tic6x_fake_sections`, `elf32_tic6x_fix_exidx_coverage`, and `elf32_tic6x_write_section` manage `SHT_C6000_UNWIND` sections, deduplicate EXIDX entries, synthesize `EXIDX_CANTUNWIND`, and rewrite PREL31 offsets after edits.
  - `elf32_tic6x_merge_attributes` merges TI ABI attributes, including stack alignment, array alignment policy, DSBT/PIC/PID flags, conformance strings, and ISA family merges via `elf32_tic6x_merge_arch_attributes`.
- Risks:
  - Backend is stateful and tightly coupled to BFD conventions; wrong `use_rela_p` or section hook ordering can silently select the wrong relocation table.
  - Many paths rely on implicit invariants (`abort()`, `BFD_ASSERT`) around PLT/GOT offsets, dynamic section existence, and DSBT base symbol availability.
  - EXIDX rewriting mutates section sizes and contents late; offset math and rawsize/size dual use are easy regression points.
  - Attribute merging issues may surface only at link time and include hard errors and warnings with asymmetric rules.
- Study notes:
  - Read in phases: relocation tables and maps; first-pass sizing (`check_relocs`/`allocate_dynrelocs`); main relocation application; unwind-table rewriting; backend macro registration.
  - The RELA vs REL split is central: same target supports both primarily for assembler/linker testcase flexibility, not equal feature coverage.
