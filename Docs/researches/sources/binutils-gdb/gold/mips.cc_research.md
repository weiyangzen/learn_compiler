# Research: sources/binutils-gdb/gold/mips.cc

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/binutils-gdb/gold/mips.cc`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/binutils-gdb/gold/mips.cc/chunk-a3afc3fb88bc-00001-of-00002_research.md` |
| 2 | 262144-449679 | `Docs/researches/chunks/sources/binutils-gdb/gold/mips.cc/chunk-a3afc3fb88bc-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-a3afc3fb88bc-00001-of-00002`

## `sources/binutils-gdb/gold/mips.cc`

- **Purpose**
  - Partial implementation of gold’s MIPS target backend. This chunk covers core target-side data structures and early implementation for relocation handling, GOT/PLT/stub management, ABI metadata parsing, and MIPS-specific symbol/object bookkeeping.
  - The file is heavily template-parameterized on ELF class (`32`/`64`) and endianness, so one codepath serves all MIPS ELF variants.

- **Important symbols and configuration**
  - `Global_got_area`, `Got_type`, `Got_tls_type`, `Special_relocation_symbol`: central enums that encode GOT partitioning, TLS GOT entry kinds, and MIPS64 relocation special-symbol semantics. Comments note ABI exposure for incremental linking, so numbering stability matters.
  - Reloc classifiers/helpers like `hi16_reloc`, `lo16_reloc`, `got16_reloc`, `tls_*_reloc`, `mips16_reloc`, `micromips_reloc`, `is_matching_lo16_reloc`: these are the dispatch predicates used throughout scanning and relocation.
  - `Mips_symbol<size>` extends `Sized_symbol<size>` with MIPS-only state:
    - ISA mode flags (`is_mips16`, `is_micromips`, `is_pic`)
    - stub/PLT bookkeeping (`la25_stub_offset_`, `lazy_stub_offset_`, `mips_plt_offset_`, `comp_plt_offset_`)
    - GOT placement (`global_got_area_`, `global_gotoffset_`, `got_only_for_calls_`)
    - MIPS16 interoperability stubs (`mips16_fn_stub_`, `mips16_call_stub_`, `mips16_call_fp_stub_`)
  - `Mips_relobj<size, big_endian>` extends `Sized_relobj_file` with per-object MIPS metadata:
    - PIC/N32 flags from ELF header
    - cached local-symbol ISA-mode bitvectors
    - `.reginfo`, `.MIPS.options`, `.gnu.attributes`, `.MIPS.abiflags` parsing results
    - per-object GOT assignment and MIPS16 stub section discovery/discard decisions
  - `Mips_got_entry` and `Mips_got_info` implement GOT reservation/counting/layout for local/global/TLS/page entries, including multi-GOT support.
  - `Mips_output_data_got`, `Mips_output_data_plt`, `Mips_output_data_la25_stub`, `Mips_output_data_mips_stubs`, `Mips_output_section_reginfo`, `Mips_output_section_options`, `Mips_output_section_abiflags`: output-section builders/writers for MIPS-specific linker artifacts.
  - `Mips_reloc_types`, `Mips_classify_reloc`, `Mips_relocate_functions`: low-level relocation format abstraction and relocation execution logic, including MIPS64’s nonstandard packed relocation encoding.
  - `Target_mips<size, big_endian>` is the main target integration point with gold, wiring scanning, relocation, section finalization, dynamic symbol handling, GP/GOT/PLT setup, ABI merging, and machine compatibility logic.

- **Dependencies visible in this chunk**
  - Depends directly on gold core facilities: `Symbol`, `Sized_symbol`, `Sized_relobj_file`, `Layout`, `Output_section`, `Output_data_got`, `Output_data_reloc`, `Copy_relocs`, `Target`, `Relocate_functions`, `Attributes_section_data`, `parameters`, and error/reporting helpers.
  - Depends on `elfcpp` for ELF structures, relocation constants, endian-aware field access, and MIPS-specific ELF helpers such as `elf_st_is_mips16`, `abi_n32`, `is_micromips`, and MIPS64 relocation record readers/writers.
  - The file assumes MIPS ABI conventions around `_gp`, GOT[0]/GOT[1], `.reginfo`, `.MIPS.options`, `.MIPS.abiflags`, MIPS16/microMIPS odd-address symbol marking, TLS offsets, and special relocation pairing.

- **Integration role**
  - This code sits between generic gold linker infrastructure and MIPS ABI requirements.
  - It translates scanned relocations into:
    - GOT reservations and concrete offsets
    - dynamic relocations and static TLS fixups
    - PLT entries and `.got.plt` slots
    - interoperability stubs for PIC/non-PIC and MIPS16/32/microMIPS boundaries
    - output ABI metadata (`.reginfo`, `.MIPS.options`, `.MIPS.abiflags`)
  - Multi-GOT logic is notable: objects can keep per-object GOT info, then later be merged or split into primary/secondary GOTs subject to the 16-bit GP-relative addressing limit.

- **Key behaviors in the visible implementation**
  - `record_global_got_symbol` forces dynsym participation for globals that need global GOT entries unless hidden/internal, and distinguishes “reloc-only” globals needed purely for dynamic relocations.
  - `count_got_symbols` demotes symbols back to local-GOT handling when symbol binding/visibility rules guarantee local resolution.
  - `lay_out_got` switches to multi-GOT mode when total estimated GOT size exceeds `MIPS_GOT_MAX_SIZE`.
  - `merge_gots`/`merge_got_with` use conservative estimates to coalesce per-object GOTs while respecting GP-relative addressing limits.
  - `do_write` in `Mips_output_data_got` performs nontrivial postprocessing:
    - seeds lazy-stub addresses into primary GOT entries
    - adjusts odd-bit encoding for MIPS16/microMIPS GOT entries
    - applies a documented “secondary GOT fixup” workaround for some multi-GOT `R_MIPS_REL32` cases
    - resolves static TLS relocations into final GOT contents during static links
  - `Mips_relobj::do_read_symbols` parses processor-specific sections directly, caching GP and register masks and detecting MIPS16 stub sections by section-name prefix.
  - `discard_mips16_stub_sections` decides which stub sections survive based on actual relocation use and associates surviving sections with local or global symbols.
  - `Mips_relocate_functions` contains the architecture-specific relocation math, including:
    - bit shuffling/unshuffling for MIPS16 and microMIPS instruction encodings
    - paired HI16/LO16, GOT16/LO16, and PCHI16/PCLO16 deferred resolution via static lists
    - GP-relative, GOT-page, TLS, and cross-ISA jump relocation behavior
    - branch/jump relaxation-like transforms such as `JALR`/`JR` to `BAL`/`B` in eligible cases

- **Risks and sharp edges**
  - The file maintains global static relocation-pair state (`hi16_relocs`, `got16_relocs`, `pchi16_relocs`) inside template specializations; correctness depends on disciplined traversal and pairing of relocations.
  - Several behaviors are ABI-sensitive and encoded by comments rather than type guarantees:
    - enum numbering stability for incremental linking
    - odd-address tagging for compressed ISAs
    - GOT[1] GNU mask semantics
  - Multi-GOT handling includes an explicit workaround (`secondary_got_relocs_` fixup) marked “needs to be investigated further”, which is a likely maintenance hotspot.
  - Stub selection/discard logic depends on relocation discovery order and section-name conventions such as `.mips16.fn.*`, `.mips16.call.*`, `.mips16.call.fp.*`.
  - Many relocation paths use conservative overflow checks and instruction rewriting; mistakes here would manifest as runtime control-flow corruption, especially for cross-mode jumps and GP/TLS addressing.
  - `Mips_relobj` owns some heap state (`attributes_section_data_`) but other allocated objects/stub sections/GOT entries rely on wider linker lifetime management; ownership is non-obvious.

- **Study notes**
  - Best entry points in this chunk:
    1. `Mips_symbol` and `Mips_relobj` for per-symbol/per-object state.
    2. `Mips_got_info` plus `Mips_output_data_got::lay_out_got` for GOT lifecycle.
    3. `Mips_relocate_functions` for relocation semantics.
    4. `Target_mips` declarations to see how gold calls into the target.
  - The comments are unusually valuable here; many explain ABI rationale and instruction encoding details better than the code alone.
  - This chunk ends mid-implementation of PLT writing, so PLT emission details are only partially visible.

### Chunk 2: `chunk-a3afc3fb88bc-00002-of-00002`

## `sources/binutils-gdb/gold/mips.cc` (partial chunk)

**Purpose**
This chunk is the core of gold’s MIPS backend write/finalize/relocate path. It emits `.plt`, `.got.plt`, `.MIPS.stubs`, `.reginfo`, `.MIPS.options`, and `.MIPS.abiflags`; merges MIPS ELF flags and ABI metadata from inputs; builds dynamic tags/sections; scans relocations to decide GOT/PLT/stub needs; and applies MIPS, MIPS16, and microMIPS relocations during final link or relocatable link.

**Important symbols and configuration**
- `Mips_output_data_plt::do_write` logic in the opening fragment writes PLT header/entries plus `.got.plt`, handling standard MIPS, MIPS16, microMIPS, and 32-bit-microMIPS encodings. It uses `target_->is_output_n64()`, `is_output_r6()`, `is_output_micromips()`, and `use_32bit_micromips_instructions()` to choose encodings.
- `Mips_output_data_mips_stubs` owns lazy-binding stubs. Static opcode tables like `lazy_stub_normal_*`, `lazy_stub_micromips_*`, and `lazy_stub_micromips32_*` encode ABI/ISA-specific sequences; `make_entry`, `remove_entry`, `set_lazy_stub_offsets`, `set_needs_dynsym_value`, and `do_write` manage membership, offsets, dynsym coupling, and emission.
- `Mips_output_section_reginfo`, `Mips_output_section_options`, `Mips_output_section_abiflags` serialize MIPS-specific metadata sections and patch GP values in output.
- `Mips_copy_relocs::emit_entry` decides between turning saved relocations into dynamic relocations plus GOT records vs falling back to COPY relocs.
- `Target_mips::do_dynsym_value` decides the exported dynamic symbol value for functions, preferring PLT or `.MIPS.stubs` addresses when pointer equality or lazy binding semantics require it.
- Section factories: `rel_dyn_section`, `got_section`, `make_plt_entry`, `mips_stubs_section`, `la25_stub_section`.
- ABI/flag merge path: `mips_32bit_flags`, `elf_mips_mach`, `mips_isa_ext_mach`, `mips_isa_ext`, `update_abiflags_isa`, `infer_abiflags`, `create_abiflags`, `select_fp_abi`, `merge_obj_attributes`, `merge_obj_abiflags`, `mips_mach_extends`, `merge_obj_e_flags`.
- Finalization path: `do_finalize_sections` merges per-object metadata, creates MIPS-specific output sections/segments, finalizes PLT/stub/GOT state, emits dynamic relocs/tags, defines `_GLOBAL_OFFSET_TABLE_`, `_PROCEDURE_LINKAGE_TABLE_`, `_MIPS_STUBS_`, `_gp`, `__RLD_MAP`.
- Relocation pipeline:
  - scan/gc/emit-relocs entry points: `gc_process_relocs`, `scan_relocs`, `scan_relocatable_relocs`, `emit_relocs_scan`, `relocate_relocs`
  - special relocatable handling: `relocate_special_relocatable`
  - scan classification: `Scan::local`, `Scan::global`, `Scan::get_reference_flags`
  - application: `Relocate::should_apply_static_reloc`, `Relocate::relocate`
- `mips_info` hardcodes target defaults such as interpreter path (`/lib/ld.so.1` or `/lib64/ld.so.1`), page sizes, entry symbol `__start`, and text segment base `0x400000`.
- `Target_selector_mips<...>` instantiates 32/64-bit big/little-endian target variants.

**Dependencies**
- Heavy use of `elfcpp::Swap<N, big_endian>` for endian-correct field/instruction writes and `elfcpp` relocation/flag constants.
- Integrates with linker framework types: `Output_file`, `Layout`, `Output_section`, `Output_segment`, `Output_data_dynamic`, `Symbol_table`, `Versions`, `Stringpool`, `Sized_relobj_file`, `Relocate_info`, and `gold::scan_relocs` / `gold::relocate_section` helpers.
- Relocation execution delegates instruction semantics to `Mips_relocate_functions<size, big_endian>`.
- Depends on MIPS-specific model types such as `Mips_symbol`, `Mips_relobj`, `Mips_output_data_got`, and various stub section helpers.

**Integration role**
- This is not just “relocation code”; it is the MIPS backend’s policy layer. It decides when references become GOT entries, PLT entries, lazy stubs, LA25 stubs, COPY relocs, `.rel.dyn` entries, or direct relocations, then wires those decisions into final section layout and ELF header/dynamic tag output.
- It also enforces MIPS ABI constraints: `.gnu.hash` incompatibility, mixed 32/64-bit rejection, ABI/ASE/NaN/FP64 mismatch checks, compressed-code entry-address tagging, and `.MIPS.abiflags` / `.gnu.attributes` merging.

**Risks**
- Hand-encoded stub/PLT instruction streams are brittle; endian or ISA-mode mistakes would silently emit invalid code.
- The HI16/LO16 and GOT16/LO16 matching logic uses a mutable list of pending addends; missing or cross-section pairs trigger hard errors and are sensitive to relocation ordering.
- microMIPS compressed PLT emission has range checks (`ADDIUPC` +/-16MB) and address alignment assumptions.
- TLS optimization is explicitly unimplemented: `optimize_tls_reloc` always returns `TLSOPT_NONE`, so only conservative paths exist.
- Relocation handling mixes REL/RELA, N64 multi-operation records, special symbols (`r_ssym`), PLT/stub redirection, and cross-mode jumps; this is a high-complexity area for regressions.
- `.MIPS.options` writer appears to advance `view` through the buffer and then passes that advanced pointer to `write_output_view`; worth checking whether the API expects the original base pointer.

**Study notes**
- Read this chunk as four passes: section emission, metadata merge/finalization, relocation scanning, relocation application.
- The most important conceptual split is between standard MIPS code, MIPS16, and microMIPS; many branches only exist to preserve correct entry addresses and call mode transitions.
- Dynamic symbol values on MIPS are backend-managed, not just symbol addresses: PLT/stub addresses may be exported to preserve function pointer equality and runtime lazy binding behavior.
- If reviewing bugs, start with `Scan::global`, `do_finalize_sections`, and `Relocate::relocate`; those three functions connect most backend decisions end-to-end.
