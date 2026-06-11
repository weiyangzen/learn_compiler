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
