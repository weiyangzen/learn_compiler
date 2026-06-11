## `sources/binutils-gdb/gold/powerpc.cc` (chunk 1/2)

**Purpose**

This chunk is the core of gold’s PowerPC target backend. It defines target-specific ELF object wrappers, PowerPC relocation helpers, GOT/PLT/glink/branch-table emitters, stub grouping and relaxation machinery, ABI/version handling, and early relocation scanning for TLS, IFUNC, TOC, and branch-stub decisions.

**Important symbols and configuration**

- `Powerpc_relobj<size, big_endian>` extends `Sized_relobj_file` with PowerPC-specific per-object state:
  - Tracks `.got2`/`.opd`/`.toc`/`.rela.toc` special sections, `st_other` locals, `.gnu.attributes`, TOC optimization suppression bits, OPD entry mapping, GC references into `.opd`, 14-bit branch presence, and per-section stub-table assignment.
  - `set_abiversion`, `scan_opd_relocs`, `make_toc_relative`, `make_got_relative`, `do_relocate_sections` are key entry points.
- `Powerpc_dynobj<size, big_endian>` mirrors some `.opd` and attribute handling for shared objects.
- `Target_powerpc<size, big_endian>` is the target driver:
  - owns GOT/PLT/IPLT/LPLT/`.glink`/`.branch_lt`/dynamic reloc sections, save/restore thunks, branch records, stub tables, TLS helper symbols, Power10 and ABI flags.
  - major hooks: `gc_process_relocs`, `scan_relocs`, `do_relax`, `relocate_section`, `scan_relocatable_relocs`, `do_define_standard_symbols`, `do_finalize_sections`.
- `Powerpc_copy_relocs` customizes COPY-reloc emission by peeking at saved dynamic relocations.
- `Got_type` distinguishes standard/small GOT and TLS-specific GOT entry classes.
- `Track_tls`, `Scan`, `Relocate` are nested helper classes:
  - `Track_tls` validates the relocation marker protocol around `__tls_get_addr`.
  - `Scan` classifies relocations, requests PLT/GOT entries, emits dynamic relocations, flags PIC errors, and enables/blocks optimizations.
- Section emitters:
  - `Output_data_got_powerpc`
  - `Output_data_plt_powerpc`
  - `Output_data_glink`
  - `Output_data_brlt_powerpc`
  - `Output_data_save_res`
- Stub machinery:
  - `Stub_control` groups executable input sections for stub placement.
  - `Stub_table` owns per-group PLT-call and long-branch stubs plus stub-local `.eh_frame`.
  - `Branch_info` records a branch relocation and later decides whether it needs a PLT or long-branch stub.
- Relocation helpers:
  - `is_branch_reloc`, `is_plt16_reloc`, `is_got_reloc`
  - `at_tls_transform`
  - `Powerpc_relocate_functions` writes bitfield/word relocations with overflow checking.
- Static target metadata is specialized via `Target_powerpc<32/64, be/le>::powerpc_info`.

Important visible options/flags influencing behavior:
- `--relocatable`, `--shared`, PIC/PIE output, `--combreloc`
- TLS optimization / `tls_get_addr_optimize`
- TOC optimization / `toc_optimize`
- `stub_group_size`, `stub_group_multi`
- Power10 stub selection
- `plt_thread_safe`, `plt_align`, `plt_static_chain`
- `emit_stub_syms`
- `ld_generated_unwind_info`

**Dependencies**

- Relies heavily on gold core abstractions: `Symbol_table`, `Layout`, `Output_section`, `Output_data_*`, `Relobj`, `Sized_target`, `Copy_relocs`, `gc`, `tls`, `errors`.
- `elfcpp` supplies ELF types, relocation enums, endian-aware reads/writes, PPC64 localentry decoding, and section/symbol header access.
- `.gnu.attributes` parsing is delegated to `Attributes_section_data`.
- Uses DWARF unwind constants for linker-generated `.eh_frame` data.

**Integration role**

- Object ingestion:
  - `do_make_elf_object` selects `Powerpc_relobj` for relocatables / `--just-symbols` executables and `Powerpc_dynobj` for DSOs.
  - `do_read_symbols` and `do_read_relocs` enrich generic ELF loading with PowerPC ABI, `.opd`, TOC, and attribute semantics.
- Symbol/runtime ABI setup:
  - Defines `_GLOBAL_OFFSET_TABLE_`, `_SDA_BASE_`, `.TOC.`, and TLS helper aliases.
  - Merges processor-specific ABI/attribute state into target-wide output settings.
- Final-link code generation:
  - Builds `.got`, `.plt`, `.rela.plt`, `.glink`, `.branch_lt`, IPLT/LPLT, and optional save/restore helper code.
  - Generates lazy-binding and local-entry-specific stubs, including Power10 PC-relative forms.
- Relaxation:
  - Collects branches during scan, partitions sections into stub groups, iteratively sizes and places stubs, retries with smaller groups on reachability failure, and updates output section offsets.
- Unwind integration:
  - Creates `.eh_frame` FDEs for `.glink` and certain stubs late in relaxation so unwind info matches final stub layout.

**Risks and tricky areas**

- Very high cross-product complexity: `32/64` x `big/little endian` x `ELFv1/ELFv2` x PIC/non-PIC x Power10/non-Power10.
- `.opd` handling is heuristic and layout-sensitive; irregular 16-byte/24-byte entry spacing degrades to warnings and less optimization confidence.
- TOC/TLS optimizations depend on exact instruction-shape matching; unexpected codegen disables optimization and may warn globally (`set_no_toc_opt`, `set_no_tprel_opt`).
- Stub sizing is iterative and can oscillate; code mitigates this with retry limits, size thresholds, and stub regrouping.
- IFUNC rules are subtle:
  - some relocations must force PLT/IPLT use,
  - unsupported dynamic reloc forms intentionally error out.
- Branch reachability logic is fragile because it depends on final section placement, localentry offsets, and whether TOC-less forms require alternate stub families.
- This chunk ends mid-`Scan::global`, so the full global-relocation handling path is not visible here.

**Study notes**

- Read this file in layers:
  1. `Target_powerpc` state and lifecycle hooks.
  2. `Powerpc_relobj` / `Powerpc_dynobj` ABI and `.opd` handling.
  3. `Scan` relocation classification rules.
  4. `do_relax` + `Stub_control` + `Stub_table`.
  5. Output writers for GOT/PLT/glink/branch tables.
- For ABI understanding, track:
  - `abiversion()`
  - `.opd` presence
  - PPC64 `st_other` localentry encoding
  - `.TOC.` and TOC save/restore conventions.
- For codegen, the hard-coded instruction constants are the actual emitted linker stubs; they are not just decoding helpers.
- The visible chunk is enough to understand section creation, stub layout, and many relocation policy decisions, but not the complete relocation application path or the full `Scan::global` logic.
