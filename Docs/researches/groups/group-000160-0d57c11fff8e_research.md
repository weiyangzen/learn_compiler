## `sources/binutils-gdb/binutils/objdump.c`

Purpose: main `objdump` CLI implementation. It parses switches, opens BFD objects/archives, selects dump modes, and dispatches to format-specific routines for headers, sections, symbols, relocations, DWARF/STABS/CTF/SFrame, and disassembly. The file is the orchestration layer between `libbfd`, `libopcodes`, debug readers, and target-private dump handlers.

Important symbols/configuration:
- Global option state drives nearly all behavior: e.g. `dump_section_contents`, `dump_symtab`, `dump_dwarf_section_info`, `disassemble`, `disassemble_all`, `process_links`, `decompressed_dumps`, `unicode_display`, `disassembler_color`.
- `usage()` and `long_options[]` define the CLI surface, including generic dump options and target-private `-P/--private`.
- `objdump_private_vectors[]` registers target-specific handlers from other files.
- Disassembly pipeline centers on `disassemble_data()`, `disassemble_section()`, `disassemble_bytes()`, and `find_symbol_for_address()`. `struct objdump_disasm_info` carries BFD, reloc, symbol-list, and disassembler callback context.
- Section filtering uses `struct only`, `add_only()`, `process_section_p()`, `free_only_list()`.
- Debug/source integration uses `show_line()`, `slurp_file()`, `index_file()`, `update_source_path()`, `print_files`.
- DWARF loading/display path uses `load_specific_debug_section()`, `load_debug_section()`, `dump_dwarf_info()`, `dump_dwarf_section()`, `dump_global_variable_info()`.
- Archive/object dispatch is via `display_file() -> display_any_bfd() -> display_object_bfd() -> dump_bfd()`.

Dependencies:
- Heavy dependency on BFD APIs: section iteration, symbol tables, relocs, file-format probing, synthetic symbols, section contents, endianness, separate debuginfo, archive traversal.
- Uses libopcodes disassembler APIs via `disassembler()`, `struct disassemble_info`, style-aware printing callbacks.
- Uses binutils support modules for demangling, DWARF/STABS/debug readers, diagnostics, path handling, UTF-8/control sanitization, and optional `debuginfod`, `ctf`, `sframe`, `mmap`.

Integration role:
- Central executable for GNU `objdump`.
- Consumes target-private descriptors declared in `objdump.h`.
- Bridges generic file iteration and output formatting with target/backend-specific logic from BFD/libopcodes/debug helpers.
- Supports separate debuginfo recursion and linked-debug-file processing, so it also coordinates multi-BFD workflows.

Risks:
- Extensive global mutable state makes behavior highly order-dependent and hard to reason about across multiple files or recursive linked-debug dumps.
- Many paths reinterpret raw section contents manually; size/overflow checks exist in places but correctness depends on BFD metadata and careful offset math.
- `sanitize_string()` uses static storage, so reuse is not thread-safe and nested call patterns could be fragile.
- Disassembly/reloc matching includes heuristics for variable-length instructions and overlapping sections; comments explicitly note imperfect cases.
- Source-file and debuginfo loading add filesystem/network variability (`debuginfod`, `mmap`, separate debug files).
- Jump-visualization code mutates a global `detected_jumps` list and contains custom list/sort/group logic that is nontrivial to audit.

Study notes:
- Read `main()` first for CLI state, then `dump_bfd()` for high-level execution order.
- For disassembly, trace `disassemble_data()` into `disassemble_section()` and then `disassemble_bytes()`.
- For symbolic address printing, study `compare_symbols()`, `find_symbol_for_address()`, `objdump_print_addr_with_sym()`.
- For debug info, separate generic section loading (`load_debug_section`) from display dispatch (`debug_displays[i].display`).
- The file mixes UI formatting, file I/O, symbol resolution, and debug decoding orchestration; understanding it by subsystem is easier than linearly.

## `sources/binutils-gdb/binutils/objdump.h`

Purpose: small interface for objdump target-private dump extensions. It lets generic `objdump.c` discover per-format `-P/--private` options and invoke matching dump handlers.

Important symbols/configuration:
- `extern int wide_output;` exposes shared formatting state to target-private dump files.
- `struct objdump_private_option` models a named private sub-option with a mutable `selected` flag set by `objdump.c`.
- `struct objdump_private_desc` is the plugin descriptor: `help`, `filter`, `dump`, and `options`.
- Declares known target descriptors: `objdump_private_desc_elf32_avr`, `objdump_private_desc_xcoff`, `objdump_private_desc_pe`, `objdump_private_desc_mach_o`.

Dependencies:
- Relies on `FILE` and `bfd *`; consumers are expected to include BFD and stdio-related headers before or with this header.
- Coupled directly to `objdump.c`’s `objdump_private_vectors[]` and option-decoding logic.

Integration role:
- Defines the ABI between generic objdump core and format-specific private dump implementations.
- Enables new target-specific private dumps without changing the core dispatch model beyond vector registration.

Risks:
- `selected` flags are mutable shared state on static option arrays, so handlers are not reentrant/thread-safe.
- Interface is minimal; target code must self-manage validation and output conventions.

Study notes:
- This header is best understood alongside `dump_target_specific()` in `objdump.c`.
- The pattern is descriptor-based, not callback registration at runtime; extensions are compile-time linked.

## `sources/binutils-gdb/binutils/od-elf32_avr.c`

Purpose: AVR-specific implementation of `objdump -P/--private` dumps for ELF files. It adds memory-usage reporting, `.avr.prop` decoding, and AVR device-info note decoding.

Important symbols/configuration:
- `options[]` exposes `mem-usage`, `avr-prop`, `avr-deviceinfo`.
- `elf32_avr_filter()` currently accepts any ELF-flavoured BFD, despite the file being AVR-specific.
- `deviceinfo` stores flash/RAM/EEPROM layout and device name.
- Note parsing path: `elf32_avr_get_note_section_contents()` -> `elf32_avr_get_note_desc()` -> `elf32_avr_get_device_info()`.
- Memory usage path: `elf32_avr_get_truncated_size()` and `elf32_avr_get_memory_usage()`, then `elf32_avr_dump_mem_usage()`.
- AVR property section decoding delegates to backend helpers like `avr_elf32_load_property_records()` and `avr_elf32_property_record_name()`.

Dependencies:
- Depends on ELF note layout types (`Elf_External_Note`, `Elf_Internal_Note`) and AVR backend helpers from `elf32-avr.h`.
- Uses objdump private descriptor API from `objdump.h`.
- Reads raw sections via BFD.

Integration role:
- Exported through `objdump_private_desc_elf32_avr`, which `objdump.c` can select for `-P`.
- Provides higher-level AVR-specific reporting than generic section dumping.

Risks:
- `elf32_avr_filter()` only checks ELF flavour, so applicability appears broader than “AVR ELF” unless constrained elsewhere.
- `elf32_avr_get_device_info()` copies raw note bytes directly into `deviceinfo`; endianness/packing assumptions are implicit.
- Several bounds checks exist, but string-table and note parsing still depends on well-formed section contents.
- Memory-usage reporting is heuristic and section-name based; it will miss nonstandard layouts.

Study notes:
- The safest path to understand is `elf32_avr_dump_mem_usage()`: it shows note decoding plus derived reporting.
- `elf32_avr_get_truncated_size()` is a defensive helper worth noting; it caps nonsensical section sizes to avoid overflow/UB.
- `elf32_avr_dump_avr_prop()` mostly formats data already parsed by backend code.

## `sources/binutils-gdb/binutils/od-macho.c`

Purpose: Mach-O-specific `objdump -P/--private` support. It inspects Mach-O headers, load commands, maps, dyld metadata, code signatures, compact unwind data, two-level hints, and related linkedit payloads.

Important symbols/configuration:
- `options[]` exposes `header`, `section`, `map`, `load`, `dysymtab`, `codesign`, `seg_split_info`, `compact_unwind`, `function_starts`, `data_in_code`, `twolevel_hints`, `dyld_info`.
- `mach_o_filter()` restricts handling to `bfd_target_mach_o_flavour`.
- Translation tables map numeric Mach-O constants to names: CPU types, file types, header flags, load commands, thread flavours, platforms, tools, codesign magics, etc.
- Core dump entrypoints include `dump_header()`, `dump_section_map()`, `dump_load_commands()`, `dump_dysymtab()`, `dump_dyld_info()`, `dump_code_signature()`, `dump_function_starts()`, `dump_data_in_code()`, `dump_build_version()`.
- Compact unwind analysis is split between object-style `dump_obj_compact_unwind()` and executable-style `dump_exe_compact_unwind()`.

Dependencies:
- Strong dependency on Mach-O BFD internals and structs from `mach-o.h`, `mach-o/external.h`, `mach-o/codesign.h`, `mach-o/unwind.h`.
- Uses generic helpers like `read_leb128()` and BFD section/content access.
- Integrates through `objdump.h` descriptor API.

Integration role:
- Exported via `objdump_private_desc_mach_o`.
- Acts as a specialized inspection layer for Mach-O metadata that generic objdump output would not decode meaningfully.

Risks:
- Much of the code manually parses binary payloads from offsets/sizes inside load commands; malformed files can stress bounds logic.
- Verbose dump routines often assume command-specific auxiliary tables or strings are readable once offsets are trusted.
- Several displays are architecture-specific or partial, e.g. compact unwind only meaningfully handled for selected CPUs, some load commands only summarized.
- `load_and_dump()` and similar helpers are read-only but rely on exact sizes from file metadata; failure paths emit diagnostics rather than hard-stop.

Study notes:
- Start with `mach_o_dump()` to see how private options map to dump routines.
- `dump_load_command()` is the main switchboard for Mach-O load-command decoding.
- The code-signing and dyld-info paths are the most binary-format-heavy parts; they are good targets for careful offset/length auditing.
- The translation tables are central to readable output and document which Mach-O constants this code knows how to render.
