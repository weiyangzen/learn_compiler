# Research: sources/binutils-gdb/binutils/od-pe.c

Source group: `group-000161-3787209624bc`
Grouped report: `Docs/researches/groups/group-000161-3787209624bc_research.md`

## `sources/binutils-gdb/binutils/od-pe.c`
- Purpose: `objdump` private-format backend for PE/COFF binaries. It recognizes PE-flavoured BFDs, exposes `header` and `sections` sub-options, and prints DOS header, PE image header, optional header, and section table data.
- Important symbols/configuration: `options[]` maps CLI subcommands; `objdump_private_desc_pe` registers `pe_help`, `pe_filter`, and `pe_dump`. `targ_info[]` maps `IMAGE_FILE_MACHINE_*` values to display names and architecture-specific optional-header sizing. `file_flag_xlat[]` and `section_flag_xlat[]` decode bitflags; `dump_alignment()` handles `IMAGE_SCN_ALIGN_*`.
- Dependencies: Heavy use of BFD byte-order helpers (`bfd_h_get_{8,16,32}`), file I/O (`bfd_seek`, `bfd_read`), PE/COFF layout headers from `coff/internal.h`, `coff/external.h`, `coff/pe.h`, `libpei.h`, and shared objdump globals like `wide_output`.
- Integration role: Invoked through `objdump_private_desc_pe` when `objdump` selects a private dumper for a COFF-flavour file. `pe_dump_obj()` distinguishes full PE executables with DOS stubs from PE object files and normalizes both into `dump_pe()`.
- Risks: Several comments mark incomplete decoding (`DllCharacteristics`, data directory, PE core files). `e_lfanew` is read with `bfd_h_get_16` in some paths despite being a 32-bit field elsewhere in the file, which is worth scrutinizing. There are raw offset-based reads with limited bounds validation beyond read failure. Stub-message detection is heuristic and intentionally partial.
- Study notes: Follow `pe_dump_obj() -> dump_pe() -> dump_pe_file_header()/dump_pe_sections_header()`. Compare the `AOUTSZ` vs `PEPAOUTSZ` branches to see how 32-bit and PE32+ layouts are split. The file is display-oriented, not a general validator.
