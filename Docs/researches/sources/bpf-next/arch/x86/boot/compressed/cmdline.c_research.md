# Research: sources/bpf-next/arch/x86/boot/compressed/cmdline.c

Source group: `group-000900-30d3b435827e`
Grouped report: `Docs/researches/groups/group-000900-30d3b435827e_research.md`

## `sources/bpf-next/arch/x86/boot/compressed/cmdline.c`
- Purpose: adapts the generic early command-line parser to the compressed-boot environment, including extended 64-bit command-line pointers.
- Important symbols/configuration: local `fs` emulation, inclusion of `../cmdline.c`, `get_cmd_line_ptr()`, exported `cmdline_find_option()` and `cmdline_find_option_bool()`.
- Dependencies/integration: depends on `boot_params_ptr` from `misc.h`; combines `hdr.cmd_line_ptr` and `ext_cmd_line_ptr`.
- Integration role: shared parser surface for compressed ACPI, KASLR, mem_encrypt, and other early decompressor features.
- Risks: direct pointer dereference instead of segmented access means it assumes the command line is already identity-accessible in the decompressor environment.
- Study notes: this wrapper is one reason `initialize_identity_maps()` in `ident_map_64.c` explicitly maps the command-line region.
