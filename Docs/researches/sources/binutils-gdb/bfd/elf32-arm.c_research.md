# Research: sources/binutils-gdb/bfd/elf32-arm.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/binutils-gdb/bfd/elf32-arm.c`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/binutils-gdb/bfd/elf32-arm.c/chunk-8987538858aa-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/binutils-gdb/bfd/elf32-arm.c/chunk-8987538858aa-00002-of-00003_research.md` |
| 3 | 524288-612225 | `Docs/researches/chunks/sources/binutils-gdb/bfd/elf32-arm.c/chunk-8987538858aa-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-8987538858aa-00001-of-00003`

## `sources/binutils-gdb/bfd/elf32-arm.c` (chunk 1/3)

- **Purpose:** This chunk establishes the core of BFD’s 32-bit ARM ELF backend. It defines relocation semantics, linker hash/object state, PLT/GOT/TLS/FDPIC support, interworking and long-branch veneer generation, core-note parsing/writing, and link-time erratum handling for Cortex-A8, VFP11, STM32L4XX, and ARMv8-M CMSE secure gateways.

- **Important symbols and configuration:**
  - Relocation plumbing starts with `elf32_arm_howto_table_1/2/3`, `elf32_arm_howto_from_type`, `elf32_arm_info_to_howto`, `elf32_arm_reloc_map`, `elf32_arm_reloc_type_lookup`, and `elf32_arm_reloc_name_lookup`. These map ELF ARM relocation numbers and BFD relocation codes to `reloc_howto_type` descriptors.
  - ABI/backend configuration is driven by macros like `RELOC_SECTION`, `RELOC_SIZE`, `SWAP_RELOC_IN/OUT`, `ARM_ELF_ABI_VERSION`, `INTERWORK_FLAG`, `ELF_DYNAMIC_INTERPRETER`, `DEFAULT_STACK_SIZE`, `STUB_SUFFIX`, and branch-range constants such as `ARM_MAX_FWD_BRANCH_OFFSET` and `THM2_MAX_*`.
  - Stub/veneer machinery is encoded via `enum elf32_arm_stub_type`, `stub_definitions`, `struct elf32_arm_stub_hash_entry`, `find_stub_size_and_template`, `arm_type_of_stub`, `elf32_arm_create_stub`, `elf32_arm_size_stubs`, and `elf32_arm_build_stubs`.
  - ARM-specific linker/object state is centralized in `struct elf32_arm_link_hash_table`, `struct elf32_arm_link_hash_entry`, `struct elf_arm_obj_tdata`, `_arm_elf_section_data`, and local helper structs like `arm_plt_info`, `arm_local_iplt_info`, `fdpic_local`, `fdpic_global`, `a8_erratum_fix`, and `a8_erratum_reloc`.

- **Dependencies visible in this chunk:**
  - Heavy dependence on generic BFD/ELF infrastructure from `bfd.h`, `libbfd.h`, `elf-bfd.h`, `elf-vxworks.h`, plus ARM-specific ABI headers `elf/arm.h`, `elf32-arm.h`, `cpu-arm.h`.
  - Uses ELF object attributes (`Tag_CPU_arch`, `Tag_CPU_arch_profile`, `Tag_THUMB_ISA_use`) to decide Thumb-only, Thumb-2, BLX availability, and erratum applicability.
  - Integrates with generic linker services such as `_bfd_elf_create_got_section`, `_bfd_elf_create_dynamic_sections`, `_bfd_elf_link_hash_newfunc`, `_bfd_elf_link_hash_copy_indirect`, `_bfd_elfcore_make_pseudosection`, `elfcore_write_note`, and symbol-table helpers.

- **Integration role in the linker/backend lifecycle:**
  - Early lifecycle hooks: `elf32_arm_mkobject`, `elf32_arm_link_hash_table_create`, `create_got_section`, `create_ifunc_sections`, `elf32_arm_create_dynamic_sections`.
  - Pre-allocation/link layout: `bfd_elf32_arm_get_bfd_for_interworking`, `bfd_elf32_arm_add_glue_sections_to_bfd`, `bfd_elf32_arm_process_before_allocation`, `elf32_arm_setup_section_lists`, `elf32_arm_next_input_section`, `group_sections`, `elf32_arm_size_stubs`.
  - Post-layout/stub materialization: `elf32_arm_build_stubs`, `bfd_elf32_arm_allocate_interworking_sections`, `bfd_elf32_arm_vfp11_fix_veneer_locations`, `bfd_elf32_arm_stm32l4xx_fix_veneer_locations`.
  - Object metadata preparation: `bfd_elf32_arm_init_maps` collects `$a/$t/$d` mapping symbols used later for mixed code/data handling and byteswapping.

- **Major behaviors in this chunk:**
  - **Relocations:** comprehensive ARM/Thumb/TLS/GOT/PLT/FDPIC relocation descriptions, including GNU vtable and CMSE-related cases.
  - **Core dumps:** `elf32_arm_nabi_grok_prstatus`, `elf32_arm_nabi_grok_psinfo`, `elf32_arm_nabi_write_core_note` handle Linux/ARM note formats.
  - **PLT/TLS/FDPIC:** static instruction templates for ARM/Thumb PLT entries and TLS trampolines; `arm_elf_fill_funcdesc` and `.rofixup` support FDPIC function descriptors.
  - **Interworking/stubs:** templates for ARM↔Thumb veneers, PIC/non-PIC variants, Thumb-only/M-profile variants, TLS-call veneers, Cortex-A8 workaround veneers, and CMSE secure gateway veneers.
  - **Errata scans:** Cortex-A8 scanning inspects Thumb-2 page-crossing branches; VFP11 scan decodes VFP instructions and tracks anti-dependencies; STM32L4XX handling begins here and the chunk ends mid-function.

- **Risks and tricky areas:**
  - Architecture-dependent behavior is spread across many attribute checks; wrong `Tag_CPU_arch`/profile metadata can silently change stub style, BLX usage, or erratum fixes.
  - Stub sizing/layout is iterative and stateful (`layout_sections_again`, `stub_group`, per-stub offsets, dedicated CMSE sections). Small layout changes can cascade into different veneer decisions.
  - CMSE import-library preservation is strict: missing or shifted veneers can emit warnings/errors, and CMSE stubs that are “too far” call `xexit(1)`.
  - Cortex-A8 workaround logic depends on 4KB page boundaries and relocation sorting; it is sensitive to exact section placement.
  - `_arm_elf_section_data` mixes mapping-symbol, erratum, relocation-count, and unwind-edit state in one per-section extension, so consumers must respect the section kind.
  - This code allocates many parallel arrays for locals (`elf32_arm_allocate_local_sym_info`); correctness depends on symbol-count consistency and careful bounds handling.

- **Study notes:**
  - If tracing branch veneer decisions, start with `arm_type_of_stub` and then follow `elf32_arm_create_stub` → `arm_size_one_stub` → `arm_build_one_stub`.
  - If tracing PLT/IFUNC behavior, follow `elf32_arm_get_plt_info`, `create_ifunc_sections`, and the `arm_plt_info` fields.
  - If tracing CMSE support, focus on `cmse_scan`, `set_cmse_veneer_addr_from_implib`, and dedicated stub-section helpers.
  - If tracing mixed code/data and endian-sensitive writes, note `bfd_elf32_arm_init_maps`, `elf32_arm_section_map_add`, `put_arm_insn`, `put_thumb_insn`, and `put_thumb2_insn`.
  - This is only the first chunk; key relocation application/writeout paths such as `elf32_arm_final_link_relocate` and the rest of STM32L4XX handling are not yet visible here.

### Chunk 2: `chunk-8987538858aa-00002-of-00003`

## `sources/binutils-gdb/bfd/elf32-arm.c`

Partial-view notes for the middle/back half of the ARM ELF BFD backend. This chunk is the core link-time relocation and ABI-policy machinery for 32-bit ARM ELF, plus erratum scanning, interworking veneers/stubs, `.plt/.got` synthesis, unwind table repair, and EABI attribute merging.

**Purpose**
- Implements ARM-specific final-link behavior after generic ELF logic: relocation evaluation, PLT/GOT/TLS entry allocation and emission, ARM/Thumb interworking stubs, IFUNC/FDPIC handling, unwind table normalization, and final dynamic section population.
- Encodes target-policy knobs from linker params into `elf32_arm_link_hash_table`, then uses them throughout relocation and stub generation.
- Repairs/normalizes ARM metadata sections: `.ARM.exidx`, ARM attributes, ELF header flags, glue sections, and output ABI markers.

**Important symbols and configuration**
- `bfd_elf32_arm_stm32l4xx_erratum_scan`: scans Thumb executable sections for problematic `ldm/vldm` patterns tied to STM32L4xx errata; records veneer work items in per-section ARM data. Rejects unpatchable cases inside non-final IT-block positions.
- `bfd_elf32_arm_set_target_params`: centralizes linker option state such as `target1_is_rel`, `target2_reloc`, `fix_v4bx`, `use_blx`, `vfp11_fix`, `stm32l4xx_fix`, `pic_veneer`, `fix_cortex_a8`, `fix_arm1176`, CMSE import-lib settings, and warning suppressors.
- Interworking veneer helpers:
  - `insert_thumb_branch`
  - `elf32_thumb_to_arm_stub`
  - `elf32_arm_create_thumb_stub`
  - `elf32_arm_to_thumb_stub`
  - `elf32_arm_bx_glue`
  - `elf32_arm_begin_write_processing`
- Dynamic relocation / PLT / GOT helpers:
  - `elf32_arm_allocate_dynrelocs`, `elf32_arm_allocate_irelocs`, `elf32_arm_add_dynreloc`
  - `elf32_arm_allocate_plt_entry`, `elf32_arm_populate_plt_entry`
- TLS helpers:
  - `dtpoff_base`, `tpoff`
  - `elf32_arm_tls_relax`
  - large TLS cases in `elf32_arm_final_link_relocate` and `elf32_arm_check_relocs`
- Main relocation engine:
  - `elf32_arm_final_link_relocate`: very large switch over ARM/Thumb/TLS/FDPIC/group relocations; applies range checks, PLT/stub redirects, Thumb-bit handling, copy/relative/IFUNC dynamic relocation decisions.
  - `elf32_arm_relocate_section`: drives per-reloc symbol lookup, TLS relaxation, discarded-section handling, and error reporting.
- Unwind/exidx repair:
  - `add_unwind_table_edit`, `adjust_exidx_size`, `insert_cantunwind_after`
  - `elf32_arm_fix_exidx_coverage`, `elf32_arm_update_relocs`
- ABI / attributes / file-header policy:
  - `bfd_arm_get_mach_from_attributes`, `elf32_arm_object_p`
  - `elf32_arm_set_private_flags`, `elf32_arm_copy_private_bfd_data`
  - `elf32_arm_merge_eabi_attributes`, `tag_cpu_arch_combine`
  - `elf32_arm_init_file_header`, `elf32_arm_print_private_bfd_data`

**Dependencies visible in this chunk**
- Heavy dependence on BFD/ELF backend services: `bfd_get_*`, `bfd_put_*`, `_bfd_final_link_relocate`, `_bfd_elf_final_link`, `_bfd_elf_section_offset`, `SWAP_RELOC_*`, `elf_section_data`, `elf_hash_table`, `bfd_link_*`, `elf_link_hash_traverse`, `bfd_elf_string_from_elf_section`.
- Relies on ARM-specific backend tables/macros/helpers defined elsewhere in the same backend: relocation howtos, PLT instruction templates, stub classification (`arm_type_of_stub`), branch-type markers (`ST_BRANCH_TO_*`), section-private ARM data, mapping-symbol infrastructure, IFUNC/FDPIC bookkeeping.
- Uses ELF object attributes (`Tag_*`, `EF_ARM_*`) as first-class compatibility inputs, not just informational metadata.

**Integration role**
- This chunk is where generic ELF linking becomes ARM-specific binary rewriting.
- `elf32_arm_check_relocs` and `elf32_arm_late_size_sections` perform the sizing/bookkeeping pass.
- `elf32_arm_relocate_section` and `elf32_arm_final_link_relocate` perform actual relocation resolution and code patching.
- `elf32_arm_finish_dynamic_symbol` and `elf32_arm_finish_dynamic_sections` emit runtime-facing PLT/GOT/REL data.
- `elf32_arm_final_link` writes processed stub/glue sections after generic final link.
- Unwind coverage repair and GC helpers ensure ARM exception metadata stays valid after section layout and garbage collection.

**Risks**
- Bitfield-heavy instruction rewriting is brittle: ARM/Thumb BL/BLX, MOVW/MOVT, ALU group relocations, TLS trampolines, and exidx reloc rebasing all depend on exact encoding rules.
- Many code paths differ by mode and ABI: ARM vs Thumb vs Thumb-only, PIC vs static, FDPIC vs normal ELF, VxWorks vs generic ELF, IFUNC vs normal symbol, TLS GD/IE/GDESC variants. Regressions can be extremely target-specific.
- Several paths warn but continue, especially interworking/type mismatches and attribute conflicts; link success does not guarantee safe runtime behavior.
- Erratum scanners and exidx editors mutate metadata based on decoded instructions/entries, so malformed or unexpected inputs can degrade into warnings, skipped fixes, or unsupported-reloc failures rather than clean normalization.

**Study notes**
- Read this chunk in passes:
  1. `elf32_arm_check_relocs` for preallocation/bookkeeping.
  2. `elf32_arm_late_size_sections` for section sizing and stub/GOT/PLT reservation.
  3. `elf32_arm_relocate_section` + `elf32_arm_final_link_relocate` for actual relocation semantics.
  4. `elf32_arm_finish_dynamic_symbol/sections` for emitted runtime structures.
- Pay special attention to how `branch_type`, `plt_offset`, `got.offset`, TLS `tls_type`, and `globals->use_rel` flow through relocation logic; those are the main state pivots.
- The `.ARM.exidx` code is not generic unwind parsing; it is coverage repair plus duplicate-elision logic tied to section ordering and later relocation rewriting.

### Chunk 3: `chunk-8987538858aa-00003-of-00003`

## `sources/binutils-gdb/bfd/elf32-arm.c`

Partial-view notes for the tail of the ARM ELF BFD backend. This chunk is mostly about final-link/write-time ARM-specific fixups and backend registration.

- **Purpose**
  - Emits ARM mapping symbols (`$a/$t/$d`) for linker-generated code/data regions, PLT entries, glue sections, and stubs so downstream tools can distinguish ARM, Thumb, and data regions correctly.
  - Rewrites output section contents during final write for ARM-specific ABI/runtime needs: unwind table edits (`.ARM.exidx`), code byteswapping, Cortex-A8 erratum branches, VFP11 veneers, and STM32L4xx veneer generation.
  - Customizes ELF symbol I/O, program headers, synthetic PLT symbols, section flag handling, and ARM-specific target registration for normal ELF, FDPIC, and VxWorks variants.
  - Validates/merges ARM ELF private flags across input objects during linking.

- **Important symbols and configuration**
  - `get_arm_elf_section_data`, `_arm_elf_section_data`: per-section ARM backend state storage, including mapping symbol arrays and erratum lists.
  - `output_arch_syminfo`: callback context used by mapping/stub symbol emission helpers.
  - `enum map_symbol_type`, `elf32_arm_output_map_sym`: central abstraction for outputting `$a/$t/$d` symbols and recording them in section map data.
  - PLT mapping path:
    - `elf32_arm_output_plt_map_1`
    - `elf32_arm_output_plt_map`
    - behavior varies by `is_vxworks`, `fdpic_p`, `using_thumb_only`, `FOUR_WORD_PLT`, and Thumb stub presence.
  - Stub/glue handling:
    - `arm_stub_claim_sym`, `elf32_arm_output_stub_sym`, `arm_map_one_stub`
    - `elf32_arm_output_arch_local_syms` drives symbol emission for data-only sections, ARM↔Thumb glue, BX veneers, long-call stubs, PLT, TLS trampolines.
  - Import library filtering:
    - `elf32_arm_filter_cmse_symbols` keeps only functions with matching `CMSE_PREFIX` gateway symbols.
    - `elf32_arm_filter_implib_symbols` switches between CMSE-specific filtering and generic ELF global-symbol filtering.
  - `.ARM.exidx` handling:
    - `offset_prel31`, `copy_exidx_entry`
    - `elf32_arm_write_section` can delete or insert unwind entries while preserving/adjusting PREL31 encodings.
  - Erratum handling:
    - Cortex-A8: `make_branch_to_a8_stub`
    - STM32L4xx: instruction encoders (`create_instruction_*`), stub fillers, and `stm32l4xx_create_replacing_stub_*` routines for `ldmia`, `ldmdb`, `vldm`.
  - Symbol encoding:
    - `elf32_arm_swap_symbol_in` normalizes Thumb symbols into internal branch metadata.
    - `elf32_arm_swap_symbol_out` writes Thumb-defined symbols back as `STT_FUNC` with low-bit set.
  - Backend configuration tables/macros:
    - `elf32_arm_size_info`
    - large block of `#define elf_backend_* ...`
    - repeated `#include "elf32-target.h"` to instantiate normal ELF, FDPIC, and optionally VxWorks target vectors.
  - Target/format helpers:
    - `elf32_arm_modify_segment_map`, `elf32_arm_additional_program_headers` for `PT_ARM_EXIDX`
    - `elf32_arm_get_synthetic_symtab` synthesizes `foo@plt` symbols by decoding `.plt` and `.rel.plt`.
    - `elf32_arm_section_flags`, `elf32_arm_lookup_section_flags`
    - `elf32_arm_copy_special_section_fields` sets ARM OS-specific section metadata, especially `SHT_ARM_EXIDX`.
  - Merge logic:
    - `elf32_arm_merge_private_bfd_data` checks endianness, EABI compatibility, architecture/machine merging, BE8 constraints, APCS/VFP/soft-float mismatches, and interworking warnings.

- **Dependencies visible in this chunk**
  - Heavy coupling to BFD/ELF internals: `bfd`, `asection`, `Elf_Internal_Sym`, `elf_link_hash_entry`, `elf_section_data`, `elf_elfheader`, `bfd_hash_traverse`, `elf_link_hash_traverse`, relocation/symbol swap helpers, `_bfd_error_handler`.
  - Depends on ARM backend-global state from `elf32_arm_hash_table(info)` and many external templates/macros/functions not defined here, such as PLT entry templates, stub metadata, Thumb/ARM instruction writers/readers, and EABI merge helpers.
  - Uses ELF/ARM ABI constants and OS-specific modes: `SHT_ARM_EXIDX`, `SHF_ARM_PURECODE`, `EF_ARM_BE8`, `ELFOSABI_ARM_FDPIC`, VxWorks hooks.

- **Integration role**
  - This is late-stage backend logic: it runs after relocation/layout decisions exist and just before bytes hit the output file.
  - It bridges abstract linker decisions into concrete ELF artifacts:
    - symbol tables reflect Thumb/ARM state correctly,
    - output sections contain patched branches/veneers,
    - unwind tables remain valid after dedup/editing,
    - target vectors advertise correct ARM backend behavior to the generic ELF machinery.

- **Risks / tricky areas**
  - Branch-range math is fragile and architecture-specific; several paths explicitly emit errors if veneer/stub jumps exceed encodable range.
  - Mapping-symbol correctness is critical for later code/data interpretation and byteswapping; missing or misordered entries can corrupt output handling.
  - STM32L4xx replacement logic is assertion-heavy and encodes many instruction-shape assumptions; malformed/unexpected encodings likely fail hard.
  - `.ARM.exidx` editing mixes raw-content copying with synthetic PREL31 generation; off-by-one/offset mistakes would silently break unwinding.
  - `elf32_arm_merge_private_bfd_data` contains compatibility policy, not just parsing; changing it can alter linker acceptance/rejection behavior across toolchains.
  - The backend is macro-configured in-place for multiple target variants; seemingly local macro edits can affect normal ELF, FDPIC, and VxWorks instantiations.

- **Study notes**
  - Read `elf32_arm_output_arch_local_syms` first to understand when ARM emits mapping symbols and for which linker-generated sections.
  - Then trace `elf32_arm_write_section`, which is the main final-write mutation point for errata, unwind edits, and byteswapping.
  - The STM32L4xx block is effectively a small instruction-synthesis subsystem; study the `create_instruction_*` helpers before the higher-level stub constructors.
  - The `elf32-target.h` inclusion pattern is important: this file is not just implementation, it is also a target-definition template driver.
