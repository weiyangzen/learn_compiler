## `sources/binutils-gdb/gold/dwp.cc`
Purpose: standalone `dwp` utility that reads `.dwo` inputs or existing `.dwp` packages and emits a merged DWARF package file; it also supports `--verify-only` against `.debug_cu_index`.

Important symbols/configuration:
- `Dwo_file` owns input ELF handling, section discovery, string-table remapping, unit-index parsing, and verification.
- `Sized_relobj_dwo<size, big_endian>` is a minimal `Sized_relobj` adapter so `dwp` can reuse libgold ELF/object access without full linker behavior.
- `Dwp_output_file` owns target metadata, output section accumulation, `.debug_str.dwo` pooling, CU/TU indexes, ELF header/section-header emission.
- `Dwp_output_file::Dwp_index` implements the DWARF package hash/index tables with open addressing and grow-on-2/3-full behavior.
- `Dwo_name_info_reader` and `Unit_reader` are `Dwarf_info_reader` specializations for extracting `DW_AT_GNU_dwo_name` / `DW_AT_GNU_dwo_id` and building `Unit_set`s.
- CLI options: `--exec`, `--output`, `--verbose`, `--verify-only`, `--version`.

Dependencies:
- Internal gold/libgold infrastructure: `object.h`, `fileread.h`, `dirsearch.h`, `stringpool.h`, `dwarf_reader.h`, `compressed_output.h`.
- ELF/DWARF decoding via `elfcpp.h`, `elfcpp_file.h`, `dwarf.h`.
- GNU tooling glue: `getopt.h`, `libiberty.h`, `bfdver.h`.

Integration role:
- Bridges executable DWARF references, raw `.dwo` files, and prior `.dwp` files into a single package format compatible with the DWARF package file spec.
- Reuses gold’s file/ELF abstractions but is operationally a separate utility, not normal link-time code.

Risks:
- Heavy manual ownership: copied section buffers and `Unit_set` objects are heap-allocated and passed around without RAII.
- Index serialization/parsing writes/reads many fields as 32-bit values even though offsets/sizes are tracked with wider typedefs.
- `record_target_info` has a `TODO`; subsequent mixed-target inputs are effectively not validated.
- `.debug_str_offsets.dwo` remapping assumes a flat 4-byte table and valid string offset map ordering.

Study notes:
- Read `main` first, then `Dwo_file::read`, then `Dwp_output_file::finalize`.
- The key data flow is: scan sections -> merge `.debug_str.dwo` -> copy shared sections -> parse CUs/TUs -> append contributions -> write package indexes and ELF container.

## `sources/binutils-gdb/gold/dwp.h`
Purpose: small shared header for the `dwp` utility, defining basic types, assertions, and error-reporting hooks borrowed from gold.

Important symbols/configuration:
- `section_size_type` and `section_offset_type` standardize in-memory section length/offset handling.
- `is_prefix_of` is the local helper used throughout section-name scanning.
- `Exit_status`, `gold_exit`, `gold_fatal`, `gold_warning`, `gold_info`, `gold_unreachable`, `gold_assert`.
- `convert_types` / `convert_to_section_size_type` enforce lossless narrowing.

Dependencies:
- Pulls in `config.h`, `system.h`, `ansidecl.h`, basic C/C++ headers, and forward declarations for major gold classes.

Integration role:
- Serves as the lightweight contract between `dwp.cc` and the wider gold utility/runtime layer.

Risks:
- `gold_assert` routes to `gold_unreachable`, so assertion failures are fatal rather than recoverable.
- `section_offset_type` is `ptrdiff_t`; signed arithmetic is intentional but worth tracking around large sections.

Study notes:
- This file is mostly infrastructure; the interesting behavior is in consumers like `dwp.cc`.

## `sources/binutils-gdb/gold/dynobj.cc`
Purpose: ET_DYN/shared-object support inside gold: reading dynamic symbols and version metadata from input DSOs, computing output hash tables, and building ELF version sections.

Important symbols/configuration:
- `Dynobj` sets default `soname_`, tracks `DT_NEEDED`, and exposes ELF/GNU hash builders.
- `Sized_dynobj<size, big_endian>` reads `SHT_DYNSYM`/fallback `SHT_SYMTAB`, GNU version sections, `SHT_DYNAMIC`, and populates `Read_symbols_data`.
- `find_dynsym_sections`, `read_dynsym_section`, `read_dynamic`, `base_read_symbols`, `do_add_symbols`.
- Hash builders: `compute_bucket_count`, `elf_hash`, `gnu_hash`, `create_elf_hash_table`, `create_gnu_hash_table`.
- Versioning machinery: `Verdef`, `Verneed`, `Versions`, including `.gnu.version`, `.gnu.version_d`, `.gnu.version_r` serialization.

Dependencies:
- `parameters.h`, `script.h`, `symtab.h`, `dynobj.h`, `elfcpp.h`.
- Relies on `Object`/`Sized_relobj_file` interfaces and global `parameters`.

Integration role:
- This is the loader/parser path for shared-library metadata during linking, and also the producer for dynamic linker tables in the final output.
- `Versions` ties version scripts plus symbol-table state into emitted ELF version sections.

Risks:
- Many structural assumptions are hard failures: expected section types, links, version record layouts, `DT_NULL` termination.
- GNU hash generation mutates symbol order/index assignment; consumers must respect this exact ordering.
- `make_verdef_map`/`make_verneed_map` use offset walking with strict bounds checks; malformed inputs are rejected early.
- `compute_bucket_count` is heuristic and intentionally not optimized.

Study notes:
- Split the file mentally into three domains: input DSO parsing, hash-table generation, and symbol-version section generation.
- The fallback from missing `SHT_DYNSYM` to `SHT_SYMTAB` is a notable compatibility path for archive-contained DSOs.

## `sources/binutils-gdb/gold/dynobj.h`
Purpose: declarations for dynamic-object parsing and versioning support used by gold.

Important symbols/configuration:
- `Dynobj` API: `soname()`, `needed()`, unknown-needed state, hash-table builders.
- `Sized_dynobj<size, big_endian>` declares ELF-section accessors and symbol-reading/layout hooks used by the linker core.
- Versioning classes: `Version_base`, `Verdef`, `Verneed_version`, `Verneed`, `Versions`.
- `Versions::Version_table` keys entries by canonicalized `(version, filename)` stringpool keys.

Dependencies:
- `stringpool.h`, `object.h`, STL containers.

Integration role:
- Defines the contract between generic linker code, DSO parsing, and ELF version-section emission.

Risks:
- Several methods intentionally `gold_unreachable()` on invalid call sites; callers must know dynobj-vs-relobj distinctions.
- `Verneed::add_name` comment suggests dedupe semantics, but dedupe actually happens one layer up in `Versions::add_need`.

Study notes:
- Useful as a roadmap before reading `dynobj.cc`; the class split is clean and matches the implementation.

## `sources/binutils-gdb/gold/ehframe.cc`
Purpose: parses, deduplicates, lays out, and writes `.eh_frame`, plus constructs `.eh_frame_hdr` / `PT_GNU_EH_FRAME` lookup data.

Important symbols/configuration:
- `Eh_frame_hdr` writes the 4-byte header plus optional sorted FDE lookup table.
- `Fde` and `Cie` model parsed frame entries; `Cie` owns associated `Fde`s and supports merge-by-content/personality.
- `Eh_frame` drives parsing (`add_ehframe_input_section`, `read_cie`, `read_fde`), merge mapping, PLT unwind insertion, and final output emission.
- Parsing understands augmentation pieces like `z`, `L`, `R`, `P`; FDE PC decoding uses DWARF `DW_EH_PE_*` encodings.

Dependencies:
- `elfcpp.h`, `dwarf.h`, `symtab.h`, `reloc.h`, `ehframe.h`.
- Integrates with relocation tracking (`Track_relocs`), output sections, and target hooks such as `plt_fde_location()` and `ehframe_datarel_base()`.

Integration role:
- Sits in the link-time unwind pipeline: converts many input `.eh_frame` fragments into a compact merged output and optionally the runtime-searchable `.eh_frame_hdr`.

Risks:
- Parser is intentionally conservative: unsupported 64-bit `.eh_frame` lengths, unknown augmentation/encoding cases, malformed relocation layouts, or partial records cause fallback/unoptimized handling.
- If any `.eh_frame` input is unrecognized, header table generation is degraded by omitting the sorted lookup table.
- Post-map PLT FDE handling is delicate because mappings may already be frozen.
- Runtime correctness depends on relocations having been applied before header FDE sorting/PC extraction.

Study notes:
- Start with `Eh_frame::add_ehframe_input_section`, then `read_cie`/`read_fde`, then `set_final_data_size` and `do_write`.
- The merge key for CIEs is only `personality_name_ + contents_`; that is the core dedup rule.

## `sources/binutils-gdb/gold/ehframe.h`
Purpose: declarations for `.eh_frame` optimization and `.eh_frame_hdr` generation.

Important symbols/configuration:
- `Eh_frame_hdr` stores recorded FDE offsets and has helpers for translating them into sorted PC/FDE address pairs.
- `Fde`, `Post_fde`, `Cie`, `Eh_frame` declare the data model and write/layout entry points.
- `Eh_frame::Eh_frame_section_disposition` makes parsing outcomes explicit: empty, unrecognized, optimizable, end-marker.

Dependencies:
- `output.h`, `merge.h`, STL containers/maps/sets.

Integration role:
- Connects unwind-section parsing with generic output-section and merge-mapping infrastructure.

Risks:
- Data structures rely on pointer identity plus ordered comparison of `Cie` contents; lifetime/ownership must remain stable after insertion into sets/vectors.
- `Fde` uses a union keyed indirectly by `object_ == NULL`, so constructor/call-site discipline matters.

Study notes:
- The header exposes the architecture cleanly; it is a good guide before diving into the parser in `ehframe.cc`.

## `sources/binutils-gdb/gold/errors.cc`
Purpose: centralized diagnostics implementation for gold, including fatal/error/warning/info/trace paths and relocation-location-aware reporting.

Important symbols/configuration:
- `Errors` tracks `error_count_`, `warning_count_`, and per-symbol undefined-reference suppression via `undefined_symbols_`.
- `initialize_lock` and `increment_counter` provide thread-aware counting.
- Public wrappers exported to the rest of gold: `gold_fatal`, `gold_fallback`, `gold_error`, `gold_warning`, `gold_info`, `gold_trace`, `gold_error_at_location`, `gold_warning_at_location`, `gold_undefined_symbol`.

Dependencies:
- `gold-threads.h`, `parameters.h`, `object.h`, `symtab.h`, `errors.h`.

Integration role:
- This is the global diagnostics backend accessed through `parameters->errors()`.
- Relocation-aware variants depend on `Relocate_info::location()` formatting supplied elsewhere.

Risks:
- Lock initialization is deferred; correctness assumes no threads exist before parameters/lock setup completes.
- Diagnostics write directly to `stderr`/`stdout`; formatting and synchronization are simple rather than buffered/structured.
- Undefined-symbol reporting is capped per symbol (`max_undefined_error_report = 5`), which intentionally suppresses repeated noise.

Study notes:
- The file is mostly policy, not parsing logic. The undefined-symbol path is the most behavior-rich part, especially plugin/vtable follow-up hints.

## `sources/binutils-gdb/gold/errors.h`
Purpose: declaration of the global `Errors` service used across gold.

Important symbols/configuration:
- `Errors` methods for fatal/fallback/error/warning/info/trace plus location-aware templated variants.
- `undefined_symbol` accepts an explicit location string rather than deriving it internally.
- State: deferred `Lock*`, `Initialize_lock`, counters, and `Unordered_map<const Symbol*, int>` for undefined-reference throttling.

Dependencies:
- `gold-threads.h`, `<string>`, `<cstdarg>`.

Integration role:
- Provides the type behind `parameters->errors()` and the per-thread-safe diagnostics contract used throughout the linker.

Risks:
- Copy/assignment disabled, reinforcing singleton-style usage.
- Thread safety only covers internal counters/maps; callers still emit messages via this single shared object.

Study notes:
- Pair with `errors.cc`; this header is the public diagnostics surface for the rest of the codebase.

## `sources/binutils-gdb/gold/expression.cc`
Purpose: implementation of linker-script expression parsing/evaluation for gold, including symbol references, dot (`.`), operators, and built-in linker-script functions.

Important symbols/configuration:
- `Expression::Expression_eval_info` carries all evaluation context: `symtab`, `layout`, dot state, result section/alignment/type/visibility sinks, and a validity flag for not-yet-finalized values.
- Core expression node families: `Integer_expression`, `Symbol_expression`, `Dot_expression`, `Unary_expression`, `Binary_expression`, `Trinary_expression`.
- Built-ins implemented here include `ABSOLUTE`, `ALIGN`, `ASSERT`, `ADDR`, `ALIGNOF`, `CONSTANT`, `DEFINED`, `LOADADDR`, `SIZEOF`, `SIZEOF_HEADERS`, `SEGMENT_START`, `MAX`, `MIN`.
- C-facing constructors `script_exp_*` are the parser interface.

Dependencies:
- `parameters.h`, `symtab.h`, `layout.h`, `output.h`, `script.h`, `script-c.h`, `elfcpp.h`.

Integration role:
- Sits between linker-script parsing and final layout/symbol assignment, with explicit support for section-relative values and deferred validity.

Risks:
- `DATA_SEGMENT_ALIGN`, `DATA_SEGMENT_RELRO_END`, and `DATA_SEGMENT_END` are explicitly incomplete/stubbed.
- Binary/logical operator macros evaluate both operands eagerly; linker-script `&&`/`||` do not short-circuit here.
- Section-relative arithmetic in relocatable links can produce warnings or section-loss depending on operator shape.
- Dot handling is intentionally restricted; assigning dot from non-absolute non-section-safe expressions is sensitive.

Study notes:
- The most important concept is that evaluation returns both a numeric value and optional section/alignment metadata.
- Read `eval_maybe_dot` first, then `Symbol_expression`, `Dot_expression`, the operator macros, and finally the built-in function classes.
