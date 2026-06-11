# Research: sources/binutils-gdb/bfd/elf64-ppc.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/binutils-gdb/bfd/elf64-ppc.c`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/binutils-gdb/bfd/elf64-ppc.c/chunk-d29833f67169-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/binutils-gdb/bfd/elf64-ppc.c/chunk-d29833f67169-00002-of-00003_research.md` |
| 3 | 524288-543988 | `Docs/researches/chunks/sources/binutils-gdb/bfd/elf64-ppc.c/chunk-d29833f67169-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-d29833f67169-00001-of-00003`

## `sources/binutils-gdb/bfd/elf64-ppc.c` (chunk 1/3)

- Purpose: this is the BFD backend implementation for 64-bit PowerPC ELF. In the visible chunk it defines target/backend registration, relocation semantics, `.opd`/function-descriptor handling, synthetic symbol generation, linker hash/state structures, stub/GOT/PLT/TLS bookkeeping, and the early/mid link-time passes that decide how PPC64 objects are rewritten and optimized.

- Target configuration is set almost entirely through macros near the top: target names (`elf64-powerpc`, `elf64-powerpcle`), machine/arch IDs, page sizes, dynamic interpreter path, PLT sizing rules, default backend capabilities (`elf_backend_can_gc_sections`, `elf_backend_want_dynrelro`, etc.), and hook binding from generic ELF/BFD entry points to PPC64-specific functions such as `ppc64_elf_check_relocs`, `ppc64_elf_adjust_dynamic_symbol`, `ppc64_elf_finish_dynamic_sections`, and GC hooks.

- ABI handling is central. `abiversion`, `set_abiversion`, `.opd` detection, and `STO_PPC64_LOCAL_MASK` checks distinguish ELFv1 descriptor-based calling from ELFv2 local-entry/global-entry conventions. The code explicitly rejects inconsistent combinations like `.opd` in ABI v2 and invalid `st_other` local-entry bits in ABI v1.

- Relocation support is data-driven through `ppc64_elf_howto_raw[]` plus `ppc_howto_init`, `ppc64_elf_reloc_type_lookup`, `ppc64_elf_reloc_name_lookup`, and `ppc64_elf_info_to_howto`. The table is large and includes classic address/branch relocs, TOC/GOT/PLT forms, TLS relocs, GNU vtable metadata relocs, and newer Power10 PC-relative/prefix relocs such as `R_PPC64_D34`, `R_PPC64_PCREL34`, and `R_PPC64_D28`.

- Important reloc handlers visible here:
  `ppc64_elf_ha_reloc` adjusts addends for high-adjusted split immediates, including special handling for `REL16DX_HA`.
  `ppc64_elf_branch_reloc` and `ppc64_elf_brtaken_reloc` patch branch hints and account for `.opd` descriptors / ELFv2 local-entry offsets.
  `ppc64_elf_sectoff_*` convert symbol references to section-relative values.
  `ppc64_elf_toc_*` resolve TOC-relative or absolute TOC-base relocations using `_bfd_get_gp_value` / `ppc64_elf_set_toc`.
  `ppc64_elf_prefix_reloc` writes split-field 64-bit prefix+suffix instruction encodings for new Power10-style relocs.
  `ppc64_elf_unhandled_reloc` deliberately reports final-link failures for relocs that generic relocation cannot safely resolve.

- The file hardcodes many instruction encodings for emitted stubs and helper code (`BCTR`, `MTCTR_R12`, `PADDI_R12_PC`, etc.). That is ABI/binary-tooling critical: linker-generated code is assembled by writing raw instruction words, not by calling an assembler.

- `.opd` support is one of the defining responsibilities of this backend. `opd_entry_value` resolves a function descriptor entry to its code address using either relocations or raw section contents. Many later decisions use this to translate between descriptor symbols and code-entry symbols.

- Synthetic symbol generation in `ppc64_elf_get_synthetic_symtab` reconstructs code-entry “dot” symbols from `.opd` and also synthesizes `@plt` and `__glink_PLTresolve` symbols from `.dynamic`, `.glink`, and `.rela.plt`. This is integration glue for debuggers/disassemblers, not just the linker.

- Per-object and per-section state is extensive. `ppc64_elf_obj_tdata` caches GOT sections, TLS LD GOT state, and optimization flags. `_ppc64_elf_section_data` tracks section kind (`sec_opd`, `sec_toc`, `sec_stub`), branch/stub/TLS-related properties, and extra arrays for `.opd` and `.toc` analysis. These augment generic ELF section data rather than replacing it.

- Linker-global state lives in `ppc_link_hash_table`. Important fields include stub and branch hash tables, per-section TOC-group data, linker-created sections (`.glink`, `.iplt`, `.branch_lt`, `.eh_frame`, `.sfpr`), TLS helper symbol shortcuts, RELR accumulation, multi-TOC / TLS / Power10 feature flags, and iterative stub-sizing controls. This is the backend’s main cross-pass state carrier.

- Symbol model extensions matter: `ppc_link_hash_entry` links function-entry and function-descriptor symbols via `oh`, tracks fake synthesized descriptors, save/restore helper symbols, duplicate local-entry diagnostics, TLS usage masks, PLT-keep markers, and per-symbol GOT/PLT lists. `ppc64_elf_copy_indirect_symbol`, `lookup_fdh`, `make_fdh`, `add_symbol_adjust`, and `func_desc_adjust` are the core routines that reconcile old ABI `.foo` entry symbols with descriptor symbol `foo`.

- Early linker integration is visible in `ppc64_elf_before_check_relocs`, `ppc64_elf_notice_as_needed`, `ppc64_elf_archive_symbol_lookup`, and `ppc64_elf_link_just_syms`. These functions prepare ABI state, preserve archive resolution behavior across ELFv1/ELFv2 naming differences, and seed GC/TLS/stub logic before relocation scanning begins.

- `ppc64_elf_check_relocs` is the major first-pass analyzer. In the visible part it classifies relocations, marks Power10 usage, records GOT/PLT/TLS needs, detects inline-PLT and branch/stub requirements, allocates per-object GOT sections, populates per-symbol GOT/PLT reference lists, records dynamic relocation counts, and marks TOC/TLS usage on sections. This pass drives most later section sizing and optimization.

- GC and symbol-keeping logic is PPC64-specific because `.opd` creates an extra indirection layer. `ppc64_elf_gc_keep`, `ppc64_elf_gc_mark_dynamic_ref`, and `ppc64_elf_gc_mark_hook` ensure descriptor sections and their target code sections are retained together.

- The backend can auto-generate register save/restore helpers in `.sfpr` using raw instruction writers like `savegpr0`, `restfpr0_tail`, `savevr_tail`, etc. `sfpr_define` publishes linker-defined helper symbols when the runtime/compiler expects them.

- `ppc64_elf_edit` is an important sequencing hook: it invokes backend edit callbacks, synthesizes missing save/restore helpers, and canonicalizes `.TOC.` as a hidden linker-defined symbol before later passes.

- `ppc64_elf_adjust_dynamic_symbol` shows the policy layer for final-link dynamic behavior: deciding when PLT entries are actually needed, when function symbols can be localized, when copy relocs must be emitted, and when ELFv2 rules make some ELFv1-style behaviors invalid. The comments around copy reloc elimination are especially important for PPC64 function descriptors.

- `.opd` rewriting is handled by `ppc64_elf_edit_opd`. Visible logic validates `.opd` layout, detects dead or overridden descriptor entries, optionally expands 16-byte entries to add auxiliary fields, updates relocation offsets, adjusts symbol values, and pads trailing 16-byte entries for final links. This is one of the highest-risk binary-rewriting parts of the file.

- TLS handling is split across several helpers: `get_tls_mask`, `tocsave_find`, `ppc64_elf_tls_setup`, and the beginning of `ppc64_elf_tls_optimize`. The visible code tracks marker relocs (`R_PPC64_TLSGD`, `R_PPC64_TLSLD`), TOC-based TLS descriptors, `__tls_get_addr` variants, GD/LD/IE/LE transitions, and conditions that disable optimization when marker/call sequences do not line up reliably.

- Dependencies visible in this chunk are almost entirely internal binutils/BFD interfaces: `bfd`, `bfdlink`, `elf-bfd`, PPC64 ELF headers, DWARF note helpers, generic ELF dynamic-section creation, generic GC/vtable helpers, and backend callbacks provided through `ppc64_elf_params`. Several important functions are referenced but defined elsewhere in the file or project, including `ppc64_elf_set_toc`, relocation/section finishing hooks, and the callback implementations behind `params->edit` / `params->add_stub_section`.

- Risks: the code is highly stateful and order-dependent; many decisions rely on ABI version, symbol visibility, local-entry bits, TOC grouping, and whether a symbol is a descriptor or code entry. `.opd` editing and raw instruction synthesis are particularly fragile. TLS optimization intentionally disables itself on ambiguous patterns. Power10 PC-relative support introduces extra stub/localentry constraints. Copy reloc behavior around function descriptors is explicitly called out as dangerous.

- Study notes: read this file as a pipeline, not as isolated helpers. The visible ordering is meaningful: relocation tables and handlers -> symbol/object helpers -> synthetic/debug symbol support -> linker state structures -> section/hash-table creation -> relocation scan -> symbol/GC adjustments -> `.opd` rewriting -> TLS setup/optimization. This chunk ends mid-`ppc64_elf_tls_optimize`, so the later rewrite/emission phases are not visible here.

### Chunk 2: `chunk-d29833f67169-00002-of-00003`

## `sources/binutils-gdb/bfd/elf64-ppc.c`

This chunk is the PPC64 ELF linker backend’s core link-time optimization and codegen path. It covers `.toc` compaction and relocation retargeting (`ppc64_elf_edit_toc`, `adjust_toc_syms`, `xlate_pcrel_opt`), GOT/PLT sizing and dynamic reloc allocation (`allocate_got`, `allocate_dynrelocs`, `ppc64_elf_late_size_sections`), multi-TOC partitioning (`ppc64_elf_next_toc_section`, `ppc64_elf_layout_multitoc`), linker stub sizing/building (`ppc_size_one_stub`, `ppc_build_one_stub`, `ppc64_elf_size_stubs`, `ppc64_elf_build_stubs`), RELR collection/encoding, and the front half of final relocation application (`ppc64_elf_relocate_section`).

Important symbols/configuration visible here:
- `struct ppc_link_hash_table`, `struct got_entry`, `struct plt_entry`, `struct map_stub`, `struct ppc_stub_hash_entry`, plus many `R_PPC64_*` relocation codes.
- Feature flags heavily steer behavior: `do_toc_opt`, `do_multi_toc`, `multi_toc_needed`, `second_toc_pass`, `has_small_toc_reloc`, `has_optrel`, `unexpected_toc_insn`, `enable_dt_relr`, `opd_abi`, `traditional_format`, `params->power10_stubs`, `params->plt_thread_safe`, `params->plt_stub_align`, `params->tls_get_addr_opt`, `params->no_tls_get_addr_regsave`, `params->emit_stub_syms`.
- TLS state is encoded through bitmasks like `TLS_TLS`, `TLS_GD`, `TLS_LD`, `TLS_TPREL`, `TLS_DTPREL`, `TLS_GDIE`, `PLT_KEEP`, `PLT_IFUNC`.

Dependencies and integration role:
- Depends on BFD/ELF internals throughout: `_bfd_elf_link_read_relocs`, `elf_section_data`, `elf_link_hash_traverse`, `bfd_get_section_contents`, `bfd_put_32/64`, `bfd_elf64_swap_reloca_out`, `RELOC_FOR_GLOBAL_SYMBOL`, `get_sym_h`, `discarded_section`, `bfd_link_*` mode checks.
- Integrates linker layout and final emission: it sizes linker-created sections, asks for relayout via `layout_sections_again`, emits `.dynamic` tags, prepares `.glink`, `.plt`, `.got`, `.rel[a]*`, `.eh_frame`, and writes final relocations/stubs.
- `ppc64_elf_relocate_section` is the convergence point: it consumes earlier decisions about TOC edits, TLS relaxation, PLT/GOT allocation, multi-TOC grouping, and stub creation.

Key behaviors worth studying:
- TOC editing is aggressive but conservative: it finds removable `.toc` entries, rewrites relocations/addends, can retarget accesses to optimized-away TOC entries, and adjusts local/global symbols defined inside `.toc`.
- TLS relaxation mutates both instructions and relocation records so final code and `--emit-relocs` stay consistent; several GD/LD/IE/LE transitions are handled inline in `ppc64_elf_relocate_section`.
- Stub generation is iterative. The linker sizes stubs, relayouts sections, and repeats until sizes stabilize; Power10/P9 “notoc” stubs, TOC-restoring call stubs, PLT stubs, and `__tls_get_addr` special stubs all have separate builders and unwind metadata handling.
- RELR support is built by collecting candidate relative relocation addresses from GOT/PLT/local/global entries, sorting them, then emitting compact bitmap encoding.

Risks and sharp edges:
- Instruction rewriting is opcode- and offset-sensitive; many transforms require exact encodings, alignment, and endianness handling (`d_offset`, DS-form checks, prefixed instruction forms).
- Multi-pass stub sizing can fail if computed sizes drift; the code explicitly treats post-build size mismatch as an error.
- ABI splits are pervasive: old ABI/function descriptors (`.opd`) vs ELFv2 localentry handling, plus thread-safe PLT behavior and notoc stub variants.
- Dynamic relocation compatibility is gated by `ppc64_glibc_dynamic_reloc`; unsupported emitted dynamic relocations trigger warnings.
- `ppc64_elf_setup_section_lists` explicitly notes unlocked `_bfd_section_id` access and says it is not safe in multithreaded mode.

Study notes:
- Read this chunk as a pipeline: TOC/TLS optimization -> section sizing -> stub discovery/sizing -> stub emission -> final relocation fixups.
- It is worth tracing one concrete case end-to-end, such as a `R_PPC64_GOT_TLSGD16_*` sequence or a `R_PPC64_REL24[_NOTOC]` call, because the same relocation may be analyzed, rewritten, stubbed, and finally applied across multiple functions in this chunk.
- This chunk ends mid-`ppc64_elf_relocate_section`; the relocation switch is only partially visible here.

### Chunk 3: `chunk-d29833f67169-00003-of-00003`

## Partial file: `sources/binutils-gdb/bfd/elf64-ppc.c`

This chunk is the late-stage PPC64 ELF linker/backend logic: it finishes applying relocations, performs PPC64-specific instruction rewrites and overflow handling, adjusts `.opd` symbols, emits/categorizes dynamic relocations, finalizes dynamic section contents, and registers FreeBSD PPC64 target variants.

- **Purpose**
  - Completes relocation fixups for many PPC64 relocation forms, including TLS, DS/DQ-style address fields, split-field 34/28-bit relocations, and special `REL16DX_HA` encoding.
  - Handles PPC64 ABI details around `.opd`, PLT/glink, GOT, copy relocs, and dynamic tags like `DT_PPC64_GLINK`, `DT_PPC64_OPD`, and `DT_PPC64_OPT`.
  - Performs final backend output work that generic ELF code does not handle for this target.

- **Important symbols / configuration**
  - `htab->do_tls_opt`: gates TLS relaxation; visible rewrites include NOP-ing instructions and retargeting register fields when a TLS offset fits a small range.
  - `ppc64_elf_howto_table[r_type]`: central relocation metadata source; its `name`, `pc_relative`, `rightshift`, `dst_mask`, `bitsize`, and `complain_on_overflow` drive fixup behavior.
  - `offset_in_range(...)`: protects direct instruction/data patching.
  - `complain_overflow_*`: overflow policy is adjusted dynamically for code relocations by decoding the actual opcode (`cmpli`, `andi/ori/xori`, `andis/oris/xoris`).
  - `DEST_OPD` / `DEST_STUB`: error reporting distinguishes relocations targeting OPD or linker stubs.
  - `.opd` support:
    - `ppc64_elf_output_symbol_hook(...)` adjusts local symbol values using `get_opd_info`, `opd->adjust`, and `OPD_NDX(...)`.
    - OPD reloc copies are preserved when emitting relocations because output relocation rewriting would otherwise destroy needed input-state information.
  - Dynamic section handling:
    - `ppc64_elf_finish_dynamic_symbol(...)`
    - `ppc64_elf_reloc_type_class(...)`
    - `ppc64_elf_finish_dynamic_sections(...)`

- **Dependencies**
  - Heavy use of BFD/ELF internals: `bfd_get_32/64`, `bfd_put_32/64`, `bfd_alloc`, `_bfd_final_link_relocate`, `_bfd_elf_section_offset`, `_bfd_elf_link_output_relocs`, `_bfd_elf_write_linker_section_eh_frame`, `bfd_elf64_swap_dyn_in/out`.
  - Uses linker callback hooks for diagnostics: `info->callbacks->einfo` and `reloc_overflow`.
  - Relies on PPC64 backend state in `struct ppc_link_hash_table` for ABI mode, glink, GOT/PLT sections, multi-TOC flags, IFUNC state, and per-BFD extra GOT data.

- **Integration role**
  - This is clearly in the final relocation/output phase, after symbol resolution and layout are mostly fixed.
  - The code bridges generic ELF linker behavior with PPC64-specific ABI encoding rules that cannot be represented by generic relocation machinery alone.
  - `ppc64_elf_finish_dynamic_sections` also writes linker-created section contents/relocs that were not routed through the usual generic path, especially `brlt`, `glink`, and extra GOT sections.

- **Notable risks / edge cases**
  - DS relocation handling uses opcode sniffing to switch alignment from 4-byte to 16-byte multiples for `lq/lxv/stxv`; the comment explicitly calls this a hack.
  - TLS relaxation mutates instruction words directly; incorrect range checks or opcode assumptions would silently corrupt codegen.
  - Overflow policy is inferred from instruction opcode rather than reloc type, which is powerful but fragile if encodings or assumptions drift.
  - Unresolved relocations in `SEC_DEBUGGING` are treated specially because dynamic relocations are not propagated there.
  - Split-field relocations (`D34`, `PCREL34`, `D28`, etc.) are manually encoded into paired 32-bit words; these paths bypass generic relocation helpers.
  - Dynamic symbol finalization deliberately sets some PLT-backed symbols to `SHN_UNDEF` and sometimes zeroes `st_value`; this preserves runtime semantics but is subtle around function-pointer equality and null checks.
  - Multiple GOT sections are written manually by iterating linked BFDs; this is easy to miss when tracing output ownership.
  - `ppc64_elf_free_cached_info` frees cached `.opd` contents only when `reloc_count == 0`, so ownership/lifetime depends on relocation presence.

- **Study notes**
  - Start by tracing the relocation flow in order: pre-relaxation/TLS rewrites -> addend normalization -> unresolved-reloc diagnostics -> opcode-sensitive overflow mode -> final relocation application.
  - Pay attention to the distinction between generic relocation execution (`_bfd_final_link_relocate`) and PPC64-only manual encoders.
  - The `.opd` path matters only for the function-descriptor ABI; the visible code supports both OPD and non-OPD modes.
  - The FreeBSD tail section is target registration boilerplate: it re-includes `elf64-target.h` with `ELFOSABI_FREEBSD` and PPC64 big-/little-endian target names/symbols.
