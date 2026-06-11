# Research: sources/binutils-gdb/ld/ldfile.c

Source group: `group-000495-acfe2d456b92`
Grouped report: `Docs/researches/groups/group-000495-acfe2d456b92_research.md`

## `sources/binutils-gdb/ld/ldfile.c`
- Purpose: manages linker file discovery/opening, library search paths, script lookup, architecture search suffixes, and input remapping.
- Important symbols/configuration: globals `ldfile_assumed_script`, `ldfile_output_machine_name`, `ldfile_output_machine`, `ldfile_output_architecture`, `search_head`; remap support via `ldfile_add_remap`, `ldfile_add_remap_file`, `ldfile_possibly_remap_input`; BFD opening via `ldfile_try_open_bfd`; search/open orchestration via `ldfile_open_file`, `ldfile_open_file_search`; script handling via `ldfile_open_command_file[_1]`, `ldfile_find_command_file`, `processed_scripts`.
- Dependencies: BFD format/arch checks, linker emulation hooks (`ldemul_open_dynamic_archive`, `ldemul_unrecognized_file`, `ldemul_find_potential_libraries`), lexer/parser machinery for fallback script probing, plugin claiming (`plugin_maybe_claim`), filesystem helpers (`fnmatch`, `same-inode`, `lrealpath`, `make_relative_prefix`).
- Integration role: this is the generic “input resolution” layer used before symbol loading. It decides whether a path is an object/archive/script, searches `-L` directories, enforces arch compatibility, allows plugins to claim files, and prevents duplicate linker-script inclusion.
- Risks: `ldfile_try_open_bfd` mixes probing, compatibility validation, script autodetection, and plugin handoff, so control flow is subtle; remap files use a simple whitespace/`=` parser with no quoting; fallback treatment of unrecognized files as scripts can change behavior based on contents; script-search path list is temporarily spliced into the main search chain.
- Study notes: search behavior distinguishes explicit files from `-l` style archive lookups; missing-library diagnostics include static-link guidance and a hint when a library exists without the `lib` prefix.
