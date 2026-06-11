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
