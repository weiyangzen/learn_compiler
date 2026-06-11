# Research: sources/binutils-gdb/binutils/od-macho.c

Source group: `group-000160-0d57c11fff8e`
Grouped report: `Docs/researches/groups/group-000160-0d57c11fff8e_research.md`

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
