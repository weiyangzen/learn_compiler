# Research: sources/binutils-gdb/gold/target.h

Source group: `group-000446-26f6c0450942`
Grouped report: `Docs/researches/groups/group-000446-26f6c0450942_research.md`

## `sources/binutils-gdb/gold/target.h`
Purpose: central target-backend interface for `gold`. `Target` abstracts ELF/ABI/relocation behavior that varies by architecture, while `Sized_target<size, big_endian>` adds width/endianness-specific relocation, GC, TLS, PLT/GOT, and incremental-link hooks.

Important symbols/configuration:
- `Target::Target_info` is the non-virtual metadata bundle for fast access to constants: word size, endianness, `e_machine`, default linker path, page sizes, stack-exec default, common-symbol section indices/flags, attributes section/vendor, entry symbol, hash entry size, unwind section type.
- `Target` exposes many thin wrappers over `do_*` hooks. Common queried properties include `get_size`, `machine_code`, `dynamic_linker`, `default_text_segment_address`, `abi_pagesize`, `common_pagesize`, `isolate_execinstr`, `wrap_char`, `small_common_shndx`, `large_common_shndx`, `entry_symbol_name`, `unwind_section_type`.
- Target mutation/state is minimal but important: `set_processor_specific_flags`, `set_osabi`, `select_as_default_target`.
- Layout/lifecycle hooks: `new_output_section`, `finalize_sections`, `adjust_elf_header`, `define_standard_symbols`, `output_section_name`, `finalize_gnu_properties`.
- Relocation/TLS/IFUNC hooks: `reloc_symbol_index`, `reloc_addend`, `plt_address_for_global/local`, `tls_offset_for_local/global`, `function_location`, `ehframe_datarel_base`.
- Split-stack and ICF support is explicitly modeled through `is_call_to_non_split`, `calls_non_split`, `can_check_for_function_pointers`, `section_may_have_icf_unsafe_pointers`, `can_icf_inline_merge_sections`.
- `Sized_target` makes relocation processing mandatory for real backends via pure virtuals such as `gc_process_relocs`, `scan_relocs`, `relocate_section`, `scan_relocatable_relocs`, `emit_relocs_scan`, `relocate_relocs`.
- Incremental-link support is optional but clearly partitioned: `got_entry_count`, `plt_entry_count`, `first_plt_entry_offset`, `init_got_plt_for_update`, `reserve_*_got_entry`, `register_global_plt_entry`, `emit_copy_reloc`, `apply_relocation`.

Dependencies visible here:
- ELF type system from `elfcpp.h` drives ABI-typed interfaces (`Ehdr`, `Rel`, `Elf_types`, `EM`, `DT`, `ELFOSABI`).
- Global option state via `parameters->options()` affects page sizes and relaxation defaults.
- Uses many linker core types by forward declaration: `Object`, `Relobj`, `Layout`, `Symbol`, `Symbol_table`, `Output_section`, `Output_data_got_base`, `Relocatable_relocs`, `Versions`.
- Debug behavior is coupled to `debug.h` through `is_debugging_enabled(DEBUG_RELAXATION)`.

Integration role:
- This header is effectively the contract every architecture backend must satisfy.
- It separates cheap per-target constants (`Target_info`) from expensive/complex target logic (`do_*` virtuals).
- `Sized_target` is the bridge between generic linker passes and target relocation engines; generic code can dispatch on size/endianness while still reaching target-specific semantics.

Risks:
- Many default implementations call `gold_unreachable()`. A backend that advertises support indirectly (for example via target flags or code path reachability) but fails to override the corresponding hook will hard-fail at runtime.
- Several behaviors depend on global options at call time, not construction time (`abi_pagesize`, `common_pagesize`, relaxation). Backends must avoid assuming constructor-time option stability.
- The interface surface is large and loosely coupled by convention: e.g. `has_make_symbol`/`has_resolve` in `Target_info` must stay consistent with actual overrides.
- `default_text_segment_address()` silently bumps addresses to page size, which is correct for alignment but can surprise anyone expecting raw target defaults.
- Copy prevention is manual (`Target(const Target&)`, assignment operator declared private), reflecting older C++ style.

Study notes:
- Read this as two layers: `Target` for ABI/layout policy, `Sized_target` for relocation mechanics.
- The `do_*` naming pattern is the key map for backend implementations.
- For architecture research, the most consequential override sets are usually relocation scanning/application, TLS offsets, IFUNC/PLT handling, attribute merging, and relaxation.
- The default `do_section_may_have_icf_unsafe_pointers` already encodes gold’s assumptions about vtables and `.eh_frame`, which matters for safe ICF behavior.
