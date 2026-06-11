# Research: sources/binutils-gdb/bfd/elfxx-mips.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/binutils-gdb/bfd/elfxx-mips.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/binutils-gdb/bfd/elfxx-mips.c/chunk-b0703854543b-00001-of-00002_research.md` |
| 2 | 262144-521537 | `Docs/researches/chunks/sources/binutils-gdb/bfd/elfxx-mips.c/chunk-b0703854543b-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-b0703854543b-00001-of-00002`

## `sources/binutils-gdb/bfd/elfxx-mips.c`

This chunk is the core MIPS ELF backend for BFD, covering linker-side policy and relocation mechanics shared across MIPS ABIs. Visible code handles ABI/ISA feature detection, GOT/TLS/PLT accounting, MIPS16 and microMIPS stub management, ECOFF compatibility, MIPS-specific section/symbol handling, dynamic relocation emission, and the main relocation evaluation/application path.

**Purpose**
- Centralize MIPS ELF behavior that generic ELF code cannot express: multi-ABI rules, `$gp`-relative addressing, split high/low relocations, compressed ISA mode switching, IRIX/VxWorks quirks, and MIPS-specific sections like `.reginfo`, `.MIPS.options`, `.MIPS.abiflags`, `.compact_rel`, `.MIPS.xhash`.
- Act as the “policy layer” above backend callbacks from `elf_backend_data`, using BFD section/symbol abstractions but implementing MIPS-specific layout and relocation semantics.

**Important symbols and state**
- GOT/TLS model:
  - `struct mips_got_entry`, `struct mips_got_info`, `struct mips_got_page_ref`, `struct mips_got_page_entry`, `enum mips_got_tls_type`.
  - Tracks local/global GOT entries, TLS slots, page-based GOT references, relocation counts, and multi-GOT partitioning.
- Linker hash extensions:
  - `struct mips_elf_link_hash_entry` adds MIPS-specific symbol state: ECOFF `EXTR`, function/call stubs, GOT area classification (`GGA_NORMAL`, `GGA_RELOC_ONLY`, `GGA_NONE`), lazy stub flags, PLT use, readonly reloc tracking.
  - `struct mips_elf_link_hash_table` stores global linker-wide MIPS state: GOT master, stub tables, PLT layout sizes/offsets, compatibility flags, reserved GOT entries.
- Section/object-private state:
  - `_mips_elf_section_data` stores deferred HI16 reloc chains (`mips_hi16_list`) and cached option-section bytes.
  - `struct mips_elf_obj_tdata` stores ABI flags, per-object GOT, ECOFF line/debug cache, and local stub tables.
- ABI/config macros drive many branches:
  - `ABI_O32_P`, `ABI_N32_P`, `NEWABI_P`, `MICROMIPS_P`, `MIPSR6_P`, `PIC_OBJECT_P`, `SGI_COMPAT`, `IRIX_COMPAT`.
  - Size/layout helpers such as `MIPS_ELF_GOT_SIZE`, `MIPS_ELF_REL_SIZE`, `MIPS_ELF_DYN_SIZE`, `ELF_MIPS_GP_OFFSET`.

**Dependencies**
- Heavy dependence on BFD/ELF backend hooks: `get_elf_backend_data(...)`, `_bfd_elf_*`, `bfd_elf32_swap_*`, `bfd_link_*`, symbol/section helpers, and hash-table utilities from `hashtab.h`.
- Pulls in ECOFF support (`ecoff-bfd.h`, `coff/ecoff.h`) for `.mdebug` and runtime procedure table generation, so this file bridges ELF and legacy MIPS debug formats.
- Uses MIPS relocation/flag definitions from `elf/mips.h` and ELF/MIPS-specific helper macros from `elfxx-mips.h`.

**Integration role**
- Object lifecycle:
  - `_bfd_mips_elf_mkobject`, `_bfd_mips_elf_new_section_hook`, `_bfd_mips_elf_free_cached_info`.
- Section parsing/emission:
  - `_bfd_mips_elf_section_from_shdr`, `_bfd_mips_elf_fake_sections`, `_bfd_mips_elf_section_processing`.
  - Swappers for `.reginfo`, `.MIPS.options`, `.MIPS.abiflags`, `.gptab`, `.compact_rel`.
- Symbol ingestion/output:
  - `_bfd_mips_elf_symbol_processing`, `_bfd_mips_elf_add_symbol_hook`, `_bfd_mips_elf_link_output_symbol_hook`, `mips_elf_output_extsym`.
- Dynamic link setup:
  - `_bfd_mips_elf_create_dynamic_sections`, GOT/PLT section creation, dynamic relocation section creation, `.rld_map`/IRIX helper symbols, `.MIPS.xhash`.
- Relocation pipeline:
  - Classification helpers (`mips16_reloc_p`, `got16_reloc_p`, `tls_*_reloc_p`, etc.).
  - Addend extraction and shuffle/unshuffle for MIPS16/microMIPS encodings.
  - Core evaluation in `mips_elf_calculate_relocation`.
  - Field writeback in `mips_elf_perform_relocation`.
  - Dynamic relocation fallback in `mips_elf_create_dynamic_relocation`.
- GOT layout:
  - Recording (`mips_elf_record_*`), resolving, counting, sorting dynamic symbols, assigning indices, and splitting into multiple GOTs via `mips_elf_multi_got`.

**Relocation and codegen details worth studying**
- HI16/LO16 handling is deferred:
  - `_bfd_mips_elf_hi16_reloc` queues HI16-like relocations in section-private state.
  - `_bfd_mips_elf_lo16_reloc` resolves all queued partners once LO16 is seen.
  - This also covers local `R_MIPS*_GOT16`, which are treated like HI16 for addend purposes.
- MIPS16/microMIPS encodings are not standard field layouts:
  - `_bfd_mips_elf_reloc_shuffle` / `_bfd_mips_elf_reloc_unshuffle` translate between instruction encoding and logical relocation field layout.
  - Cross-ISA calls may rewrite opcodes into `JALX`, or reject unsupported branch mode changes.
- PLT/stub bytes are hardcoded as literal opcode templates:
  - Multiple variants for O32/N32/N64, R6 compact jumps, MIPS16, microMIPS, VxWorks.
  - `mips_elf_nullify_got_load` can rewrite GOT loads into zeroing instructions when an undefweak resolves to zero.
- GOT behavior is nuanced:
  - Global symbols may be forced into local GOT depending on locality, copy reloc / PLT behavior, or executable semantics.
  - Page relocs (`R_MIPS_GOT_PAGE`) are modeled separately and later resolved into page-entry ranges.
  - TLS entries have special slot counts and relocation requirements via `mips_tls_got_entries` and `mips_tls_got_relocs`.
- Multi-GOT support is explicit:
  - If one GOT exceeds 16-bit GP-relative reach, `mips_elf_multi_got` repartitions per-input GOT demands and adjusts GP offsets with `mips_elf_adjust_gp`.

**Risks / fragile areas visible in this chunk**
- Very stateful logic:
  - HI16 fixups depend on section-private linked lists; missing partner LO16s are tolerated in some cases, so behavior can be subtle.
- ABI/OS matrix complexity:
  - O32/N32/N64, MIPS16, microMIPS, R6, VxWorks, IRIX5/6 all fork logic in this file.
- Dynamic relocation correctness depends on many predicates:
  - locality, visibility, undefweak handling, PIC/shared/executable mode, section writability, and symbol table ordering.
- Multi-GOT accounting looks error-prone:
  - local/global/TLS/page counts are estimated, merged, then re-assigned; off-by-one or ordering bugs would be hard to diagnose.
- Instruction rewriting is architecture-sensitive:
  - branch/jump mode conversion, JAL-to-BAL optimization, and load nullification all assume exact opcode patterns.
- Section-name-based behavior is common:
  - several special cases key off names like `.sdata`, `.MIPS.options`, `.debug_*`, `.mips16.*`; this is pragmatic but brittle.

**Study notes**
- Best entry path for relocation behavior in this chunk:
  1. `mips_elf_calculate_relocation`
  2. `mips_elf_perform_relocation`
  3. `_bfd_mips_elf_reloc_shuffle` / `_bfd_mips_elf_reloc_unshuffle`
  4. `_bfd_mips_elf_lo16_reloc` / `_bfd_mips_elf_hi16_reloc`
- Best entry path for GOT layout:
  1. `mips_elf_record_global_got_symbol` / `mips_elf_record_local_got_symbol`
  2. `mips_elf_resolve_final_got_entries`
  3. `mips_elf_count_got_symbols`
  4. `mips_elf_multi_got`
- Best entry path for compatibility features:
  - ECOFF: `_bfd_mips_elf_read_ecoff_info`, `mips_elf_create_procedure_table`
  - section/symbol compatibility: `_bfd_mips_elf_section_from_shdr`, `_bfd_mips_elf_add_symbol_hook`
- This is only chunk 1/2 and ends mid-function at `mips_elf_make_plt_record`, so later PLT finalization and remaining linker backend hooks are not visible here.

### Chunk 2: `chunk-b0703854543b-00002-of-00002`

## `sources/binutils-gdb/bfd/elfxx-mips.c` (chunk 2)

This chunk is the core of MIPS ELF link-time backend work in BFD: relocation pre-scan, GOT/PLT/stub planning, dynamic section sizing/finalization, final relocation application, microMIPS relaxation, MIPS-specific final link output, and MIPS ABI/flag compatibility merging. It is highly target-variant-aware: SVR4-style MIPS, VxWorks, IRIX/SGI compatibility paths, MIPS16, microMIPS, n32/n64/o32, and MIPSr6 compact-branch handling all appear here.

**Important symbols and configuration**
- `_bfd_mips_elf_check_relocs`: first-pass relocation scan. Decides GOT usage, PLT/stub needs, dynamic relocation eligibility, special `__gnu_absolute_zero` handling for PIC zero-valued GOT references, VTABLE GC metadata collection, and PIC-invalid relocation diagnostics.
- `mips_elf_define_absolute_zero`: injects protected global `__gnu_absolute_zero` and forces a global GOT entry when PIC code cannot relax a zero GOT load to an immediate zero.
- `allocate_dynrelocs`, `_bfd_mips_elf_adjust_dynamic_symbol`: convert symbol-level relocation counts into `.rel[a].dyn`, PLT, copy-reloc, or lazy-stub layout decisions.
- `mips_elf_lay_out_got`, `mips_elf_estimate_stub_size`, `mips_elf_lay_out_lazy_stubs`, `mips_elf_set_plt_sym_value`, `_bfd_mips_elf_late_size_sections`: late sizing/layout pass for GOT, `.got.plt`, `.plt`, `.MIPS.stubs`, `.dynamic`, `.reginfo`, `.MIPS.abiflags`, and linker-created relocation sections.
- `_bfd_mips_elf_relocate_section`: main relocation executor. Handles REL vs RELA, multi-reloc triplets on 64-bit MIPS, compound HI16/LO16 semantics, special-case 32-bit ABI `R_MIPS_64`, discarded-section relocations, overflow/range diagnostics, and final `mips_elf_perform_relocation`.
- `_bfd_mips_elf_finish_dynamic_symbol`, `_bfd_mips_vxworks_finish_dynamic_symbol`, `_bfd_mips_elf_finish_dynamic_sections`: emit real PLT/GOT contents, dynamic tags, lazy stubs, copy relocations, dynamic relocation tables, VxWorks-specific `.rela.plt.unloaded`, and dynamic section metadata.
- `mips_finish_exec_plt`, `mips_vxworks_finish_exec_plt`, `mips_vxworks_finish_shared_plt`: materialize PLT0/header code sequences for different ABIs/targets.
- `_bfd_mips_elf_relax_section`: microMIPS relaxation engine. Shrinks LUI/LO16 sequences, converts branches to shorter encodings, shortens JAL delay slots, deletes bytes, and retargets relocations while updating symbol/reloc offsets.
- `_bfd_mips_elf_final_link`: final MIPS-specific linker pass merging `.MIPS.abiflags`, `.reginfo`, `.mdebug`, `.gptab.*`, ECOFF debug, rtproc, GP value, and scheduled LA25 stubs before/after generic ELF final link.
- `_bfd_mips_elf_merge_private_bfd_data` plus helpers `mips_elf_merge_obj_e_flags`, `mips_elf_merge_obj_attributes`, `mips_elf_merge_obj_abiflags`: cross-object compatibility checks and merged output state for ISA level, ABI, ASEs, NaN mode, FP mode/ABI, `.gnu.attributes`, and `.MIPS.abiflags`.
- `_bfd_mips_init_file_header`: sets `EI_ABIVERSION` to advertise runtime requirements like MIPS PLTs, O32 FP64, absolute-zero support, or `.MIPS.xhash`.

**Dependencies and cross-cutting state**
- Heavy dependence on generic BFD/ELF infrastructure: `bfd`, `asection`, `bfd_link_info`, ELF hash tables, dynamic symbol machinery, ECOFF debug helpers, GC hooks, and relocation helper APIs.
- Backend-global state is carried through `struct mips_elf_link_hash_table` and `struct mips_elf_link_hash_entry`: GOT partitioning, PLT offsets, stub flags, lazy-stub counts, compact relocation sizes, VxWorks/IRIX mode, microMIPS instruction mode, branch policy, ABI flags, etc.
- Many target-selection macros gate behavior: `NEWABI_P`, `ABI_64_P`, `ABI_N32_P`, `MICROMIPS_P`, `MIPSR6_P`, `SGI_COMPAT`, `IRIX_COMPAT`, `bfd_link_pic`, `SYMBOL_CALLS_LOCAL`, `LOAD_INTERLOCKS_P`.
- The code relies on many MIPS-specific relocation classifiers and instruction templates defined elsewhere in the same backend: GOT/call/branch predicates, relocation creation helpers, PLT templates, LA25 encoders, and GOT bookkeeping.

**Integration role**
- This chunk is effectively the backend’s linker policy engine for MIPS ELF.
- Early pass: `_bfd_mips_elf_check_relocs` records requirements from input relocations.
- Mid/late passes: section sizing/layout functions decide exact GOT/PLT/stub/dynamic section shapes.
- Final link/write: relocation execution, dynamic section content emission, ELF header/segment shaping, and special-section merging occur here.
- Tooling-facing output also lives here: special section metadata, synthetic PLT symbol generation, nearest-line lookup fallback via DWARF1/DWARF2/ECOFF, private ELF flag printing, target dynamic tag pretty-printing.

**Risks and tricky behavior**
- Relocation semantics are fragile: compound HI16/LO16 handling, REL addend reconstruction, multi-reloc triplets, and the special O32 use of `R_MIPS_64` all have edge-case logic.
- Relaxation mutates section bytes, reloc offsets, and symbol values in place; correctness depends on precise instruction decoding and delay-slot safety checks.
- Multiple OS/ABI dialects diverge materially: VxWorks uses RELA and distinct GOT/PLT rules, IRIX has `.mdebug`/`.rtproc`/extra PT_* handling, generic SVR4 MIPS uses lazy stubs or PLTs depending on symbol usage.
- ABI compatibility merging is strict and multi-dimensional: ISA extension lattice, 32/64-bit mode, ABI tags, ASEs, NaN encoding, FP64, `.gnu.attributes`, and `.MIPS.abiflags` can all reject or warn on mixed inputs.
- Dynamic relocation sizing is intentionally deferred and adjusted in several stages; stale assumptions about `reloc_count`, `s->size`, or sorted relocation ordering would break loaders and prelinkers.
- The `__gnu_absolute_zero` path changes runtime contract by requiring loader support, later advertised via `EI_ABIVERSION`.

**Study notes**
- Read this file as a pipeline: relocation scan -> dynamic symbol adjustment -> late section sizing -> relocation application -> dynamic section emission -> final link/write processing -> object compatibility checks.
- Track `mips_elf_link_hash_entry` fields such as `needs_plt`, `no_fn_stub`, `need_fn_stub`, `needs_lazy_stub`, `use_plt_entry`, `possibly_dynamic_relocs`, `global_got_area`, `readonly_reloc`, and `has_static_relocs`; most later decisions are derived from them.
- microMIPS relaxation logic is locally self-contained and worth studying separately: opcode descriptor tables, `check_br*` helpers, deletion via `mips_elf_relax_delete_bytes`, and relocation retagging.
- The chunk exposes how MIPS support still carries ECOFF/IRIX legacy alongside GNU/Linux and VxWorks behaviors; many “special sections” and PT_* edits exist purely for those environments.
- If following dynamic linking behavior, focus on `_bfd_mips_elf_adjust_dynamic_symbol`, `_bfd_mips_elf_finish_dynamic_symbol`, and `_bfd_mips_elf_finish_dynamic_sections`; that is where symbol-policy decisions become concrete GOT/PLT/DT entries.
